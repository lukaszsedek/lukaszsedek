# Łukasz Sędek

Infrastructure and security engineer in Warsaw, 15+ years in the field. I started in networking and systems, and these days I mostly build and secure cloud and on-prem platforms as code: Terraform, CI/CD pipelines, and the controls around web applications (WAF, identity, network segmentation).

Today my work is mostly cybersecurity: designing and automating protection for applications and infrastructure, and making those controls repeatable, testable and auditable.

## Selected projects

**[terraform-provider-barracudawaf](https://github.com/lukaszsedek/terraform-provider-barracudawaf)**
Terraform provider for Barracuda WAF, written in Go. Resources are generated from the vendor's OpenAPI spec (188 resources, 285 data sources), so the provider follows the API instead of drifting from it. Covered by unit tests, a mock WAF, and acceptance tests against a real appliance. Compatibility results are published in the repo. Available in the [Terraform Registry](https://registry.terraform.io/providers/lukaszsedek/barracudawaf).

**[simpleIPAM](https://github.com/lukaszsedek/simpleIPAM)**
Self-hosted IP address management for home labs and small networks: tenants, locations, networks and per-address records, with conflict detection, DHCP-aware "next free IP", audit log, role-based access and backups to S3, GCS or Drive. Ships as a single container with SQLite and no runtime dependencies in the backend. Multi-arch images and releases are built by GitHub Actions.

## Toolbox

Terraform · Go · GitHub Actions · Docker · AWS · Azure · Linux · networking (routing, firewalls, DNS/DHCP) · WAF and application security

## Contact

lukaszsedek[at]gmail.com
