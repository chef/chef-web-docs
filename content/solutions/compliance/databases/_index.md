+++
title = "The Chef Way of database compliance"
description = "Check a PostgreSQL database for connection logging, TLS, privileged roles, and roles without passwords with Chef InSpec. Read the findings, fix them, and record an approved exception."
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/compliance/databases"
  parent = "overview/solutions/compliance"
  title = "Database compliance"
  weight = 15
+++

A new PostgreSQL database favors getting started over locking things down.
Connections aren't logged, TLS is off, and a role created for a one-off report can stay in the database for years without a password.
None of this stops the database from working, so nothing reminds you to fix it.

PostgreSQL stores each of these settings where you can query it.
Chef InSpec runs those queries for you and compares the answers to your requirements.
The steps below write a profile that checks five requirements, run it against a PostgreSQL test database, and read what comes back.
It checks the database and changes nothing in it.

## What you'll build

A Chef InSpec profile with five controls that assert:

- The server runs an approved major version.
- Connections and disconnections are logged.
- TLS is on, and the assessment's own connection used it.
- Only approved roles are superusers.
- Every role that can log in has a password.

By the end you'll be able to run that profile, read which requirements the database doesn't meet, fix what you can, and record an approved exception for what you can't fix yet.

{{< note >}}

**What was run, and where.**
All commands and output on this page were produced with Chef InSpec 5.24.24 against PostgreSQL 16.16 running in a Docker container.
Exit codes come from running the commands.
Names, passwords, and the change ticket in the waiver are examples.

{{< /note >}}

## Before you begin

You need:

- **Chef InSpec**, from [Chef Workstation](/workstation/latest/) or a [standalone install](/inspec/latest/install/).
  Run `inspec version` to confirm it's available.
- **Docker**, to run the test database.
  To assess an existing test database instead, skip [Start a test database](#start-a-test-database) and set the connection inputs for your instance.
- **A database account that can read `pg_authid`.**
  Only a superuser can read that table, and the last control needs it.
  The test database in this guide uses the built-in `postgres` superuser.
  Don't assess a production database with a shared administrator account, and keep passwords out of the profile, input files, and command lines.

[`postgres_session`](/inspec/latest/resources/core/postgres_session/) runs the `psql` client on the target and reads its output, so the client must be installed on the target.
The PostgreSQL container image includes it, which is why this guide runs Chef InSpec against the container.

## Start a test database

Generate a password for the test database and start PostgreSQL 16 with it:

```shell
export PG_PASSWORD="$(openssl rand -hex 16)"
docker run -d --name pg-audit -e POSTGRES_PASSWORD="$PG_PASSWORD" postgres:16
```

The container starts a temporary server to set up the database and then restarts it, so wait for the server to accept connections over TCP:

```shell
until docker exec pg-audit pg_isready -q -h localhost -U postgres; do sleep 1; done
docker exec pg-audit pg_isready -h localhost -U postgres
```

```console
localhost:5432 - accepting connections
```

The image's defaults are the starting point for this guide.
Create a role that can log in but has no password, and check the settings the controls will test:

```shell
docker exec pg-audit psql -U postgres -c "CREATE ROLE report_reader LOGIN;"
docker exec pg-audit psql -U postgres -tAc "SHOW ssl;" -c "SHOW log_connections;" -c "SHOW log_disconnections;"
```

```console
CREATE ROLE
off
off
off
```

## Create the profile

A profile is a directory with an `inspec.yml` file and a `controls` directory.
[The Chef Way of SSH compliance](/solutions/compliance/ssh_baseline/) explains the layout, and [The Chef Way of custom compliance checks](/solutions/compliance/custom_compliance_checks/) covers adding resources beyond the core set.
Create the directories:

```shell
mkdir -p postgres-baseline/controls
```

Save the following as `postgres-baseline/inspec.yml`:

```yaml
name: postgres-baseline
title: PostgreSQL connection and access baseline
maintainer: Platform engineering
copyright: Example Organization
license: Apache-2.0
summary: Check the PostgreSQL major version, connection logging, TLS, and privileged roles
version: 0.1.0
inputs:
  - name: approved_major_versions
    description: PostgreSQL major versions your organization approves
    type: Array
    value: ['16', '17']
  - name: approved_superusers
    description: Roles allowed to be superusers
    type: Array
    value: ['postgres']
  - name: db_user
    description: Role the assessment connects as
    type: String
    value: postgres
  - name: db_host
    description: Database host, as seen from the target
    type: String
    value: localhost
  - name: db_port
    description: Database port
    type: Numeric
    value: 5432
```

The inputs hold the values that change between databases, so the controls stay the same when the approved versions or roles change.
The password isn't an input.
The controls read it from the `PG_PASSWORD` environment variable, which keeps it out of every file in the profile.
For more about inputs, see [the inputs reference](/inspec/latest/profiles/inputs/).

## Write the controls

Save the following as `postgres-baseline/controls/postgres.rb`:

```ruby
sql = postgres_session(
  input('db_user'),
  ENV.fetch('PG_PASSWORD'),
  input('db_host'),
  input('db_port')
)

control 'pg-01-approved-version' do
  impact 0.7
  title 'PostgreSQL runs an approved major version'
  desc 'A major version past its end of life no longer receives security fixes.'

  describe sql.query("SELECT split_part(current_setting('server_version'), '.', 1);", ['postgres']) do
    its('output') { should match(/\A(#{input('approved_major_versions').join('|')})\z/) }
  end
end

control 'pg-02-connection-logging' do
  impact 0.5
  title 'Connections and disconnections are logged'
  desc 'Connection logs show who connected and when, which an investigation needs.'

  %w(log_connections log_disconnections).each do |setting|
    describe sql.query("SHOW #{setting};", ['postgres']) do
      its('output') { should eq 'on' }
    end
  end
end

control 'pg-03-tls-enabled' do
  impact 0.7
  title 'TLS is enabled for client connections'
  desc 'Without TLS, passwords and query results cross the network in clear text.'

  describe sql.query('SHOW ssl;', ['postgres']) do
    its('output') { should eq 'on' }
  end

  describe sql.query('SELECT ssl FROM pg_stat_ssl WHERE pid = pg_backend_pid();', ['postgres']) do
    its('output') { should eq 't' }
  end
end

control 'pg-04-approved-superusers' do
  impact 1.0
  title 'Only approved roles are superusers'
  desc 'A superuser bypasses every permission check in the database.'

  superusers = sql.query('SELECT rolname FROM pg_roles WHERE rolsuper ORDER BY rolname;', ['postgres']).output.split("\n")

  describe superusers do
    it { should match_array input('approved_superusers') }
  end
end

control 'pg-05-login-roles-have-passwords' do
  impact 1.0
  title 'Every role that can log in has a password'
  desc 'A login role without a password depends entirely on pg_hba.conf to stop unauthenticated use.'

  describe sql.query('SELECT rolname FROM pg_authid WHERE rolcanlogin AND rolpassword IS NULL ORDER BY rolname;', ['postgres']) do
    its('output') { should eq '' }
  end
end
```

`postgres_session` takes the user, password, host, and port, and `query` runs one SQL statement in the database you name.
The `output` property holds the text `psql` prints, so an empty string means the query returned no rows.
`pg-05-login-roles-have-passwords` uses that: it selects the roles that can log in and have no password, and expects none.

`pg-03-tls-enabled` checks two things because `SHOW ssl` alone can mislead.
It reports the setting, not whether TLS works.
If you turn `ssl` on and PostgreSQL can't load the server certificate, `SHOW ssl` still returns `on`, and the server logs that the SSL configuration wasn't reloaded.
The second query asks `pg_stat_ssl` whether the connection the assessment made is encrypted.

Control IDs that describe the requirement, such as `pg-03-tls-enabled`, mean a report reader knows what failed without opening the profile, and a waiver file keeps pointing at the right control.
See [Write the controls](/solutions/compliance/ssh_baseline/#write-the-controls) in the SSH compliance page for more about control IDs and impact.

## Run the assessment

Check that the profile is well-formed:

```shell
inspec check postgres-baseline
```

```console
Location :   postgres-baseline
Profile :    postgres-baseline
Controls :   5
Timestamp :  2026-12-17T14:09:46+00:00
Valid :      true

No errors, warnings, or offenses
```

Run it against the container and print the exit code:

```shell
inspec exec postgres-baseline -t docker://pg-audit \
  --reporter cli json:before.json
echo $?
```

The `docker://` target runs `psql` inside the `pg-audit` container.

The output, trimmed to the control results and the summary:

```console
  ✔  pg-01-approved-version: PostgreSQL runs an approved major version
     ✔  PostgreSQL query: SELECT split_part(current_setting('server_version'), '.', 1); output is expected to match /\A(16|17)\z/
  ×  pg-02-connection-logging: Connections and disconnections are logged (2 failed)
     ×  PostgreSQL query: SHOW log_connections; output is expected to eq "on"
     expected: "on"
          got: "off"
     ×  PostgreSQL query: SHOW log_disconnections; output is expected to eq "on"
     expected: "on"
          got: "off"
  ×  pg-03-tls-enabled: TLS is enabled for client connections (2 failed)
     ×  PostgreSQL query: SHOW ssl; output is expected to eq "on"
     expected: "on"
          got: "off"
     ×  PostgreSQL query: SELECT ssl FROM pg_stat_ssl WHERE pid = pg_backend_pid(); output is expected to eq "t"
     expected: "t"
          got: "f"
  ✔  pg-04-approved-superusers: Only approved roles are superusers
     ✔  ["postgres"] is expected to contain exactly "postgres"
  ×  pg-05-login-roles-have-passwords: Every role that can log in has a password
     ×  PostgreSQL query: SELECT rolname FROM pg_authid WHERE rolcanlogin AND rolpassword IS NULL ORDER BY rolname; output is expected to eq ""
     expected: ""
          got: "report_reader"
Profile Summary: 2 successful controls, 3 control failures, 0 controls skipped
Test Summary: 2 successful, 5 failures, 0 skipped
```

Read it this way:

- `×` marks a failure and `✔` a pass.
  Each failure shows the value the database returned next to the value the control expected.
- Three controls fail: connection logging (two settings), TLS (the setting and the connection), and the role without a password.
  `pg-05-login-roles-have-passwords` returned `report_reader`, the role you created.
- `pg-01-approved-version` and `pg-04-approved-superusers` pass, so the database runs an approved version and only `postgres` is a superuser.

The exit code is `100`, which means the run completed and at least one control failed.
See [exit codes](/inspec/latest/reference/cli/) in the Chef InSpec CLI reference for the others.
The JSON file, `before.json`, records each control and test result, so keep it as dated evidence of the starting state.

## Fix the findings and reassess

Correct the database through the process your team already uses.
In the test database, turn on connection logging and give `report_reader` a password:

```shell
docker exec -i pg-audit psql -U postgres -v ON_ERROR_STOP=1 -v reader_pw="$(openssl rand -hex 16)" <<'SQL'
ALTER SYSTEM SET log_connections = 'on';
ALTER SYSTEM SET log_disconnections = 'on';
SELECT pg_reload_conf();
ALTER ROLE report_reader PASSWORD :'reader_pw';
SQL
```

The password comes from `openssl` and goes to `psql` as a variable, so it isn't written to a file or into the SQL.
Run the same profile again:

```shell
inspec exec postgres-baseline -t docker://pg-audit \
  --reporter cli json:after-fix.json
echo $?
```

```console
  ✔  pg-01-approved-version: PostgreSQL runs an approved major version
     ✔  PostgreSQL query: SELECT split_part(current_setting('server_version'), '.', 1); output is expected to match /\A(16|17)\z/
  ✔  pg-02-connection-logging: Connections and disconnections are logged
     ✔  PostgreSQL query: SHOW log_connections; output is expected to eq "on"
     ✔  PostgreSQL query: SHOW log_disconnections; output is expected to eq "on"
  ×  pg-03-tls-enabled: TLS is enabled for client connections (2 failed)
     ×  PostgreSQL query: SHOW ssl; output is expected to eq "on"
     expected: "on"
          got: "off"
     ×  PostgreSQL query: SELECT ssl FROM pg_stat_ssl WHERE pid = pg_backend_pid(); output is expected to eq "t"
     expected: "t"
          got: "f"
  ✔  pg-04-approved-superusers: Only approved roles are superusers
     ✔  ["postgres"] is expected to contain exactly "postgres"
  ✔  pg-05-login-roles-have-passwords: Every role that can log in has a password
     ✔  PostgreSQL query: SELECT rolname FROM pg_authid WHERE rolcanlogin AND rolpassword IS NULL ORDER BY rolname; output is expected to eq ""
Profile Summary: 4 successful controls, 1 control failure, 0 controls skipped
Test Summary: 5 successful, 2 failures, 0 skipped
```

Connection logging and the password check now pass.
TLS still fails, and the exit code is still `100`.
Turning on TLS takes a server certificate and a key, so it's a change you plan and roll out, and this finding stays open until then.
Keep this report next to the first one.
Together they show which findings you closed and which are still open.

## Waive an exception you've accepted

A finding you accept for a limited time belongs in a waiver, so it shows as a documented exception instead of an unexplained failure.
Save the following as `waivers.yml`:

```yaml
pg-03-tls-enabled:
  run: false
  justification: "Approved exception CHG-6120; the database listens only on a private network until the certificate rollout."
  expiration_date: 2027-03-31
```

Replace the control ID, ticket, justification, and expiration date with your own, and choose a date in the future.
Run the assessment with the waiver:

```shell
inspec exec postgres-baseline -t docker://pg-audit \
  --waiver-file waivers.yml \
  --reporter cli json:waived.json
echo $?
```

```console
  ✔  pg-01-approved-version: PostgreSQL runs an approved major version
     ✔  PostgreSQL query: SELECT split_part(current_setting('server_version'), '.', 1); output is expected to match /\A(16|17)\z/
  ✔  pg-02-connection-logging: Connections and disconnections are logged
     ✔  PostgreSQL query: SHOW log_connections; output is expected to eq "on"
     ✔  PostgreSQL query: SHOW log_disconnections; output is expected to eq "on"
  ↺  pg-03-tls-enabled: No-op
     ↺  Skipped control due to waiver condition: Approved exception CHG-6120; the database listens only on a private network until the certificate rollout.
  ✔  pg-04-approved-superusers: Only approved roles are superusers
     ✔  ["postgres"] is expected to contain exactly "postgres"
  ✔  pg-05-login-roles-have-passwords: Every role that can log in has a password
     ✔  PostgreSQL query: SELECT rolname FROM pg_authid WHERE rolcanlogin AND rolpassword IS NULL ORDER BY rolname; output is expected to eq ""
Profile Summary: 4 successful controls, 0 control failures, 1 control skipped
Test Summary: 5 successful, 0 failures, 1 skipped
```

The summary reports four successful controls, no failures, and one skipped control.
The four successes are the version, superuser, logging, and password controls, which includes the two you fixed.
The skipped control is `pg-03-tls-enabled`.
Chef InSpec reports a waived control as skipped, with your justification next to it, so the TLS requirement isn't counted as met.
Because `run: false` stops the control from running, its title shows as `No-op`.
The exit code is `101`: no control failed, and at least one was skipped.
Keep a waived control out of any figure that counts requirements the database meets.

`expiration_date` must be in the future.
After that date the waiver stops applying, and the control fails again, which is how an exception gets reviewed.
See [the waivers reference](/inspec/latest/configure/waivers/) for the full file format, and [Waive an exception you've accepted](/solutions/compliance/ssh_baseline/#waive-an-exception-youve-accepted) in the SSH compliance page for another worked example.

## Clean up

Remove the test database:

```shell
docker rm -f pg-audit
unset PG_PASSWORD
```

## Other databases and benchmarks

Published benchmarks may already cover part of what you want to check.
For PostgreSQL, the [databases coverage table](/premium_content/databases/) lists CIS audit content for versions 11, 16, and 17, and a STIG audit profile for PostgreSQL 9.x.
It lists the other engines, with their audit and remediation versions, on the same page.
Audit and remediation coverage are tracked separately, so check the versions for your database before you plan around a benchmark.

To check another engine, use its Chef InSpec resource:

- [`mysql_session`](/inspec/latest/resources/core/mysql_session/) for MySQL
- [`mssql_session`](/inspec/latest/resources/core/mssql_session/) for Microsoft SQL Server
- [`oracledb_session`](/inspec/latest/resources/core/oracledb_session/) for Oracle Database
- The [MongoDB resource pack](/inspec/resource_packs/mongodb/) for MongoDB

To check a PostgreSQL configuration file instead of a running instance, see [`postgres_conf`](/inspec/latest/resources/core/postgres_conf/) and [`postgres_hba_conf`](/inspec/latest/resources/core/postgres_hba_conf/).

## Related

- [Databases coverage](/premium_content/databases/)
- [The Chef Way of SSH compliance](/solutions/compliance/ssh_baseline/)
- [The Chef Way of custom compliance checks](/solutions/compliance/custom_compliance_checks/)
- [Chef InSpec CLI reference](/inspec/latest/reference/cli/)
- [Waivers reference](/inspec/latest/configure/waivers/)
- [Compliance solution overview](/solutions/compliance/)
