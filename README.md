# .github
Organization profile, shared workflows and contribution templates

## Reusable host checks

Call `.github/workflows/host.yml` at a full reviewed commit from a job with
`contents: read`. Each caller supplies an executable `scripts/ci` with the
same arguments developers run locally. Use `host` on pull requests, `sitl`
for the Bazel software-in-the-loop build (hermetic toolchain, frozen module
lock, native trace), `stress` for bounded nightly sanitizer and fuzz runs
and `image-plan` for metadata preflight. The workflow retains sanitized logs
and repository reports for seven days. Record the caller and workflow SHAs
when promoting evidence.

Use GitHub-hosted runners for untrusted contributions. Never pass secrets,
signing material, personal data or lab device access. Image construction and
hardware jobs need separate trusted infrastructure. Set required checks in
the consuming repository after validating the workflow on a pull request.
