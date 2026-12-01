# SecureBaseline — tested Terraform module library — manual

*One page, eight blocks. Every figure here comes from this repository's own tests and README.*

## 1. Claim
Four secure-by-default AWS modules (network, IAM baseline, logging, guardrails) pass fmt, validate, tflint, trivy and checkov in CI, with every scanner exception justified in the code. Terratest applies the logging and network examples and checks their outputs.

## 2. What it is
Reusable Terraform building blocks that make a new AWS environment safe by default: flow logs on, default security group shut, CloudTrail validated, public buckets flagged.

## 3. Demo
Capture to record: the static gates passing, and one Terratest run against a sandbox account.

![Real test run, captured 24 Nov 2026](docs/test-run.svg)
*Real `terraform fmt` and `terraform validate` output for every example, captured 24 Nov 2026. Terratest applies into a sandbox account and is not shown.*

## 4. Run it yourself
**Prerequisites:** Terraform, tflint, trivy, checkov, Go (Terratest). A sandbox AWS account for Terratest.

```bash
terraform fmt -check -recursive
terraform validate
tflint && trivy config . && checkov -d .
cd test && go test -timeout 30m
```

## 5. What you will see
All static gates pass. Terratest applies the logging and network examples, checks their outputs and destroys them; deeper behaviour assertions (default SG zero rules, NON_COMPLIANT public bucket) are planned.

On real AWS (30 Nov 2026, sandbox account, us-east-2): TestNetwork PASS (49.1 s, 12 resources) and TestLogging PASS (82.4 s, 11 resources), each applied, asserted and destroyed. Details: README, "Real-AWS test run".

## 6. 30-second talking point
> Safety you have to remember to opt into gets forgotten. These modules make it the default and are tested like code, with four scanners plus behaviour tests against a real apply.

## 7. Scope and limits
- A module library, not a platform. An organisation composes the modules into its own topology.

## 8. Links
[Repository](https://github.com/fhionnghaile/securebaseline) · [Write-up](https://padraigfhionnghaile.com/work/securebaseline/) · [README](README.md)
