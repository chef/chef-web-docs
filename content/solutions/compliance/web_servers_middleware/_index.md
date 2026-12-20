+++
title = "The Chef way of web server and middleware compliance"
description = "Use Chef InSpec to assess NGINX and Apache Tomcat configuration, TLS protocols, HTTP security headers, and certificate expiry."
draft = false
gh_repo = "chef-web-docs"

[menu.overview]
  identifier = "overview/solutions/compliance/web_servers_middleware"
  parent = "overview/solutions/compliance"
  title = "Web server compliance"
  weight = 14
+++

Web servers and middleware handle requests for your applications. A package update or deployment can change which TLS versions a server accepts, the headers it returns, or the configuration it uses. Repeatable compliance checks help you catch unexpected changes and apply the same expectations across servers.

In this guide, you'll create a Chef InSpec profile for Linux systems running NGINX and Apache Tomcat. It checks NGINX's `server_tokens` setting and certificate expiry, tests the HTTPS listener and response headers, and checks Tomcat's shutdown port and bundled applications. You'll run the profile over SSH and can combine it with published benchmarks when coverage is available.

The profile assesses the web server and middleware only; configuring them and assessing the host operating system are separate tasks.

## Before you begin

You need:

- **Chef InSpec**, from [Chef Workstation](/workstation/latest/) or a
  [standalone install](/inspec/latest/install/).
  Run `inspec version` to confirm the installation.
- **A Linux server running NGINX, Apache Tomcat, or both**, that you can reach over SSH with an account that can escalate with `sudo`.
  Chef InSpec skips controls for services that are absent.
  For Apache HTTP Server and IIS, see [Adapt the profile to other web servers and middleware](#adapt-the-profile-to-other-web-servers-and-middleware).
- **An HTTPS listener on the target server**, with OpenSSL and `curl` available on the target.
  The TLS checks need OpenSSL. The HTTP check needs `curl`.
  For SSH targets, the HTTP check also runs on the target and defaults to `https://localhost/`.
- **Your installation's paths**: the main NGINX configuration file, the certificate NGINX presents, and the Tomcat `CATALINA_BASE` directory.
  The defaults on this page are `/etc/nginx/nginx.conf`, `/etc/nginx/tls/server.crt`, and `/opt/tomcat`.

You don't need to install Chef InSpec on the server.
Chef InSpec connects over SSH and uses the server's existing OpenSSL command for TLS checks.

## Create a profile

Generate a profile:

```shell
inspec init profile web-tier-baseline
```

```text
─────────────────────────── InSpec Code Generator ───────────────────────────

Creating new profile at ./web-tier-baseline
 • Creating file README.md
 • Creating directory ./web-tier-baseline/controls
 • Creating file controls/example.rb
 • Creating file inspec.yml
```

Replace `web-tier-baseline/inspec.yml` with:

```yaml
name: web-tier-baseline
title: Web server and middleware baseline
maintainer: Example Organization, Inc.
copyright: Example Organization, Inc.
copyright_email: compliance@example.com
license: Apache-2.0
summary: Verify that NGINX and Apache Tomcat are configured to the organization's web tier standard
version: 0.1.0
supports:
  - platform-family: linux
inputs:
  - name: nginx_conf_path
    description: Path to the main NGINX configuration file
    type: String
    value: /etc/nginx/nginx.conf
  - name: tls_port
    description: Port the web server serves HTTPS on
    type: Numeric
    value: 443
  - name: site_url
    description: URL the security header checks request, from the target itself
    type: String
    value: https://localhost/
  - name: hsts_min_max_age
    description: Minimum HSTS max-age, in seconds
    type: Numeric
    value: 15768000
  - name: certificate_path
    description: Path to the certificate NGINX presents
    type: String
    value: /etc/nginx/tls/server.crt
  - name: certificate_min_days
    description: Minimum number of days a certificate must remain valid
    type: Numeric
    value: 30
  - name: tomcat_home
    description: CATALINA_BASE of the Tomcat instance to check
    type: String
    value: /opt/tomcat
```

The `inputs` contain values that vary by server and organization: configuration and certificate paths, the HTTPS port, the HSTS threshold, and the certificate expiry threshold.
Keep these values outside the controls so one profile can cover different server layouts.
Set them at run time with `--input`, or store them in an input file for each server role.
See [Chef InSpec inputs](/inspec/latest/profiles/inputs/).

The `hsts_min_max_age` default of 15768000 seconds is a six-month example threshold. Set it to the value required by your organization's policy.

The `supports` setting limits the profile to Linux, as described in [Create a profile](/solutions/compliance/ssh_baseline/#create-a-profile) in the SSH compliance page.

## Write the controls

Delete `controls/example.rb` and create `controls/web_tier.rb`:

```ruby
control 'web-01' do
  impact 'medium'
  title "Don't disclose the NGINX version"
  desc 'NGINX must not include its version in the Server response header or on error pages.'
  desc 'rationale', 'A version string tells an attacker which published vulnerabilities to try first.'
  tag 'web', 'nginx'

  only_if("NGINX isn't installed on this target.") do
    file(input('nginx_conf_path')).exist?
  end

  server_tokens = nginx_conf(input('nginx_conf_path')).params.dig('http', 0, 'server_tokens').to_a.flatten

  describe 'server_tokens in the NGINX http block' do
    subject { server_tokens }
    it { should cmp ['off'] }
  end
end

control 'web-02' do
  impact 'high'
  title 'Accept TLS 1.2 and reject older protocols'
  desc 'The HTTPS listener must accept TLS 1.2 and refuse SSL 3.0, TLS 1.0, and TLS 1.1 connections.'
  desc 'rationale', "Use the TLS versions approved by your organization's security standard."
  tag 'web', 'tls'

  describe ssl(port: input('tls_port')).protocols('tls1.2') do
    it { should be_enabled }
  end

  %w(ssl3 tls1.0 tls1.1).each do |protocol|
    describe ssl(port: input('tls_port')).protocols(protocol) do
      it { should_not be_enabled }
    end
  end
end

control 'web-03' do
  impact 'medium'
  title 'Send HTTP security headers'
  desc 'Responses must tell browsers to use HTTPS only and must not allow the site to be framed or content types to be sniffed.'
  tag 'web', 'headers'

  response = http(input('site_url'), ssl_verify: false)
  hsts_max_age = response.headers['Strict-Transport-Security'].to_s[/max-age=(\d+)/i, 1].to_i

  describe 'HSTS max-age in seconds' do
    subject { hsts_max_age }
    it { should be >= input('hsts_min_max_age') }
  end

  describe response do
    its('headers.X-Content-Type-Options') { should cmp 'nosniff' }
    its('headers.X-Frame-Options') { should match(/\A(DENY|SAMEORIGIN)\z/i) }
  end
end

control 'web-04' do
  impact 'high'
  title 'Renew the NGINX certificate before it expires'
  desc 'The certificate NGINX presents must remain valid for at least the configured number of days.'
  desc 'rationale', 'An expired certificate takes the service down for every client that validates it.'
  tag 'web', 'tls', 'certificate'

  only_if("NGINX isn't installed on this target.") do
    file(input('nginx_conf_path')).exist?
  end

  describe x509_certificate(input('certificate_path')) do
    its('validity_in_days') { should be >= input('certificate_min_days') }
    its('key_length') { should be >= 2048 }
  end
end

control 'mw-01' do
  impact 'high'
  title 'Disable the Tomcat shutdown port'
  desc "The Tomcat Server element must set port to -1 so the instance can't be stopped over the network."
  desc 'rationale', 'Anyone who can reach the shutdown port and knows the shutdown string can stop Tomcat.'
  tag 'middleware', 'tomcat'

  only_if("Tomcat isn't installed at the configured tomcat_home.") do
    file("#{input('tomcat_home')}/conf/server.xml").exist?
  end

  describe xml("#{input('tomcat_home')}/conf/server.xml") do
    its('Server/@port') { should cmp ['-1'] }
  end
end

control 'mw-02' do
  impact 'medium'
  title 'Remove Tomcat default and example applications'
  desc 'Production Tomcat instances must not deploy the examples, docs, manager, or host-manager applications.'
  tag 'middleware', 'tomcat'

  only_if("Tomcat isn't installed at the configured tomcat_home.") do
    directory("#{input('tomcat_home')}/webapps").exist?
  end

  %w(examples docs manager host-manager).each do |app|
    describe directory("#{input('tomcat_home')}/webapps/#{app}") do
      it { should_not exist }
    end
  end
end
```

These details are specific to web servers and middleware:

`nginx_conf(...).params.dig('http', 0, 'server_tokens')`
: The [`nginx_conf` resource](/inspec/latest/resources/core/nginx_conf/) parses `nginx.conf` and every file it includes into nested `params`.
  `web-01` reads `server_tokens` from the first `http` block.
  An unset `server_tokens` directive returns an empty value and fails this control; NGINX enables the directive by default.
  The `nginx_conf` resource remains experimental, so test it against one server before rollout.

`ssl(port: ...).protocols(...)`
: The [`ssl` resource](/inspec/latest/resources/core/ssl/) attempts a handshake with each protocol and reports whether the server accepted it.
  The handshake runs from the target server, so the target needs OpenSSL available.
  `web-02` checks that the listener accepts TLS 1.2 and refuses older protocols.

`http(...)` and `headers`
: The [`http` resource](/inspec/latest/resources/core/http/) runs on the target by default when Chef InSpec assesses a remote node.
  The default `https://localhost/` URL checks the target's local HTTPS listener. Set `site_url` to another URL the target can reach to test a different endpoint.
  `ssl_verify: false` disables certificate verification for this request; `web-04` checks the certificate file.
  `web-03` parses `max-age` as an integer, so `max-age=0` turns HSTS off and fails the check.

`x509_certificate`
: The [`x509_certificate` resource](/inspec/latest/resources/core/x509_certificate/) reads the certificate file and reports `validity_in_days` as the time left until it expires.
  Set `certificate_min_days` to cover your renewal lead time, so you have time to act on a failure.

`xml(...)` with `Server/@port`
: The [`xml` resource](/inspec/latest/resources/core/xml/) evaluates an XPath expression against `server.xml` and returns an array of matches.
  `@port` selects the attribute, and Tomcat's default of `8005` fails the control.

`only_if`
: Runs the control only when the condition is true, and reports it as skipped otherwise.
  The NGINX and Tomcat controls use it to skip checks for services that are absent from the target.

For shared control elements such as `impact`, `desc`, `tag`, and `cmp`, see [Write the controls](/solutions/compliance/ssh_baseline/#write-the-controls) in the SSH compliance page.

## Check the profile

```shell
inspec check ./web-tier-baseline --legacy-check
```

The legacy checker loads profile controls regardless of the workstation's operating system, so use it when the profile's `supports` setting excludes your workstation.
Checked with Chef InSpec 5.24.7.

```text
Location :   ./web-tier-baseline
Profile :    web-tier-baseline
Controls :   6
Timestamp :  2026-12-18T10:04:33+05:30
Valid :      true

No errors, warnings, or offenses
```

## Run the assessment against a server

Run the profile against a server over SSH:

```shell
inspec exec ./web-tier-baseline \
  --target ssh://admin@web01.example.com \
  --key-files ~/.ssh/id_rsa \
  --sudo
```

Use `--sudo` to read root-owned Tomcat configuration and NGINX include files on the target.

If a server uses different paths, override the inputs for that run:

```shell
inspec exec ./web-tier-baseline \
  --target ssh://admin@web02.example.com \
  --key-files ~/.ssh/id_rsa \
  --sudo \
  --input certificate_path=/etc/ssl/certs/web02.pem tomcat_home=/srv/tomcat
```

### Run it with a published benchmark

This profile checks your organization's standard.
Use published profiles for the web server, middleware, and host operating system when available.
`inspec exec` accepts more than one profile, so pass them together and assess the server in a single run:

```shell
inspec exec ./web-tier-baseline path/to/tomcat-benchmark-profile path/to/os-benchmark-profile \
  --target ssh://admin@web01.example.com \
  --key-files ~/.ssh/id_rsa \
  --sudo \
  --reporter cli json:web01-results.json
```

Pass each published profile's local path to `inspec exec`. The CLI run doesn't require Chef Automate. To get profiles from Chef Automate, download them from its [Profiles page](/automate/profiles/). Check the [Web Servers](/premium_content/web_servers/), [Applications / Middleware](/premium_content/applications_middleware/), and [Operating Systems](/premium_content/operating_systems/) coverage tables for supported versions.
Each profile reports its own results, so a reviewer can tell a finding against your standard from a benchmark finding.

## Read the results

The following output is illustrative, not from a real server. It shows NGINX and Tomcat, a missing HSTS header, and a certificate with 20 days left before expiry.

```text
Profile:   Web server and middleware baseline (web-tier-baseline)
Version:   0.1.0
Target:    ssh://admin@web01.example.com:22

  ×  web-01: Don't disclose the NGINX version
     ×  server_tokens in the NGINX http block is expected to cmp == ["off"]

     expected: ["off"]
          got: ["on"]

     (compared using `cmp` matcher)

  ✔  web-02: Accept TLS 1.2 and reject older protocols
     ✔  SSL/TLS on web01.example.com:443 with protocol == "tls1.2" is expected to be enabled
     ✔  SSL/TLS on web01.example.com:443 with protocol == "ssl3" is expected not to be enabled
     ✔  SSL/TLS on web01.example.com:443 with protocol == "tls1.0" is expected not to be enabled
     ✔  SSL/TLS on web01.example.com:443 with protocol == "tls1.1" is expected not to be enabled
  ×  web-03: Send HTTP security headers (1 failed)
     ×  HSTS max-age in seconds is expected to be >= 15768000
     expected: >= 15768000
          got:    0
     ✔  HTTP GET on https://localhost/ headers.X-Content-Type-Options is expected to cmp == "nosniff"
     ✔  HTTP GET on https://localhost/ headers.X-Frame-Options is expected to match /\A(DENY|SAMEORIGIN)\z/i
  ×  web-04: Renew the NGINX certificate before it expires (1 failed)
     ×  x509_certificate /etc/nginx/tls/server.crt validity_in_days is expected to be >= 30
     expected: >= 30
          got:    20
     ✔  x509_certificate /etc/nginx/tls/server.crt key_length is expected to be >= 2048
  ×  mw-01: Disable the Tomcat shutdown port
     ×  XML /opt/tomcat/conf/server.xml Server/@port is expected to cmp == ["-1"]

     expected: ["-1"]
          got: ["8005"]

     (compared using `cmp` matcher)

  ×  mw-02: Remove Tomcat default and example applications (1 failed)
     ×  Directory /opt/tomcat/webapps/examples is expected not to exist
     expected Directory /opt/tomcat/webapps/examples not to exist
     ✔  Directory /opt/tomcat/webapps/docs is expected not to exist
     ✔  Directory /opt/tomcat/webapps/manager is expected not to exist
     ✔  Directory /opt/tomcat/webapps/host-manager is expected not to exist


Profile Summary: 1 successful control, 5 control failures, 0 controls skipped
Test Summary: 10 successful, 5 failures, 0 skipped
```

`web-04` is the finding to act on first.
It has a deadline: after the certificate expires, clients that check it will reject the connection.

`web-03` shows `got: 0` because the response has no `Strict-Transport-Security` header.
A header with `max-age=0` reports the same value and fails the same way.

Chef InSpec skips a service's controls when that service is absent and reports the `only_if` message, not a pass:

```text
  ↺  mw-01: Disable the Tomcat shutdown port
     ↺  Skipped control due to only_if condition: Tomcat isn't installed at the configured tomcat_home.
```

For exit codes, saving scan evidence, and recording an accepted exception as a waiver, follow the same steps as for any profile:

- [Check the exit code](/solutions/compliance/ssh_baseline/#check-the-exit-code)
- [Keep the results](/solutions/compliance/ssh_baseline/#keep-the-results)
- [Waive an exception you've accepted](/solutions/compliance/ssh_baseline/#waive-an-exception-youve-accepted)

## Check an image before release

If your release process builds a server image, use [Test Kitchen](/workstation/latest/tools/kitchen/) to launch a test instance from that image and run this profile as its Chef InSpec verifier.
Configure the Test Kitchen driver to use your image; add this verifier section to the relevant suite in `kitchen.yml`:

```yaml
suites:
  - name: web-image
    verifier:
      name: inspec
      inspec_tests:
        - path: ../web-tier-baseline
      inputs:
        site_url: https://localhost/
```

The snippet configures the verifier only; the Test Kitchen driver and image settings depend on your platform. It uses no Chef Infra cookbook convergence.
When using a test image, account for the difference between its certificate and the production certificate:

- The `x509_certificate` resource checks the certificate file at `certificate_path`. A test certificate may have a shorter validity period than the production certificate, so set `certificate_min_days` appropriately for the test suite.
- Use the same profile version in the test suite and in production.

## Adapt the profile to other web servers and middleware

These controls target NGINX and Tomcat on Linux. For another server, replace the product-specific controls with checks for its configuration and keep platform-specific checks in a profile that supports the target operating system. The examples below show Apache HTTP Server and IIS.

### Apache configuration

For Apache HTTP Server, use [`apache_conf`](/inspec/latest/resources/core/apache_conf/) to check directives. This control checks that Apache sets `ServerTokens` to `Prod`:

```ruby
control 'apache-01' do
  impact 'medium'
  title 'Limit Apache version details'
  desc 'Require Apache to set ServerTokens to Prod.'

  describe apache_conf do
    its('ServerTokens') { should cmp 'Prod' }
  end
end
```

If the Apache configuration uses `Include` directives, it must define `ServerRoot` for `apache_conf` to read the included files.

### Windows web server

IIS runs on Windows. Set the profile's platform support to Windows and run it against the server over WinRM, as described in the [Chef InSpec CLI reference](/inspec/latest/reference/cli/):

```yaml
supports:
  - platform-family: windows
```

To require an HTTPS binding for a site, use [`iis_site`](/inspec/latest/resources/core/iis_site/):

```ruby
control 'iis-01' do
  impact 'medium'
  title 'Require HTTPS for the default site'
  desc 'Require Default Web Site to bind to HTTPS on port 443 for www.example.com.'

  describe iis_site('Default Web Site') do
    it { should have_binding('https :443:www.example.com sslFlags=Ssl') }
  end
end
```

Replace the example site and host names with the values from your IIS configuration.

For other middleware, look for a core Chef InSpec resource that reads its configuration format. If no resource fits, see [The Chef way of custom compliance checks](/solutions/compliance/custom_compliance_checks/) for resource packs and custom resources.

## Assess web servers across your fleet

Choose a scan method based on how you manage the server. If Chef Infra Client manages it, enable the [Compliance Phase](/client/latest/features/chef_compliance_phase/) and configure it to run this profile with client runs. Otherwise, run the profile on demand with `inspec exec` over SSH, or use Chef Automate when you need recurring scans and centralized compliance reporting.

For the Chef Automate workflow, add servers with [SSH credentials](/automate/node_credentials/) or through a supported [node integration](/automate/node_integrations/). Install the profile from the [Chef Automate Profiles page](/automate/profiles/) in your namespace, then create a recurring [scan job](/automate/scan_jobs/). Chef Automate sends scan results to [compliance reporting](/automate/reports/).

## Fix what fails

For a published benchmark finding, check whether remediation content covers that product and benchmark version. Audit and remediation coverage can differ; the [Web Servers](/premium_content/web_servers/) and [Applications / Middleware](/premium_content/applications_middleware/) pages list supported versions. See [compliance remediation](/solutions/compliance/#compliance-remediation) before applying a remediation cookbook.

Chef InSpec reports failures; it doesn't change the server configuration. For findings from this profile:

- **NGINX or Tomcat setting:** Correct it through your normal configuration or change process, then run the profile again.
- **Certificate expiry:** Renew the NGINX certificate and rerun the profile. Confirm that it meets the `certificate_min_days` threshold.
- **Accepted exception:** Record a justification and expiry date with the [waiver process](/solutions/compliance/ssh_baseline/#waive-an-exception-youve-accepted).

## Where to go next

This profile checks your organization's web-tier requirements; it doesn't replace a published benchmark. For broader coverage, add the profiles that match your web server, middleware, and Linux versions. Check the [Web Servers](/premium_content/web_servers/), [Applications / Middleware](/premium_content/applications_middleware/), and [Operating Systems](/premium_content/operating_systems/) coverage tables before choosing profiles.

For help filtering and exporting results and accounting for accepted exceptions, see [Prepare for a compliance assessment](/solutions/compliance/#prepare-for-a-compliance-assessment).

## Related

- [Compliance solution overview](/solutions/compliance/)
- [The Chef way of SSH compliance](/solutions/compliance/ssh_baseline/)
- [The Chef way of virtual machine compliance](/solutions/compliance/vm_compliance/)
- [The Chef way of custom compliance checks](/solutions/compliance/custom_compliance_checks/)
- [Web server benchmark coverage](/premium_content/web_servers/)
- [Applications and middleware benchmark coverage](/premium_content/applications_middleware/)
- [Chef InSpec `nginx_conf` resource](/inspec/latest/resources/core/nginx_conf/)
- [Chef InSpec `ssl` resource](/inspec/latest/resources/core/ssl/)
- [Chef InSpec `http` resource](/inspec/latest/resources/core/http/)
- [Chef InSpec `x509_certificate` resource](/inspec/latest/resources/core/x509_certificate/)
- [Chef InSpec inputs](/inspec/latest/profiles/inputs/)
