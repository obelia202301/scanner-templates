# scanner-templates

> **Authorized testing and defensive research only.** Use these templates only on systems you own or have explicit written permission to test. Do not use them against any other target.

Custom detection templates and notes for [nuclei](https://github.com/projectdiscovery/nuclei) and xray, written and tuned by me.

## What is here

- Self-written detection templates for nuclei and xray
- Tuning notes: matcher/extractor choices, severity calibration, and why a check is written the way it is
- False-positive notes: what triggered a false alarm in practice and how the template was adjusted

## What is not here

- No scanner binaries or third-party tool distributions — get nuclei/xray from their official sources
- No weaponized payloads, exploit chains, or post-exploitation tooling
- No real target data, credentials, or customer information

## Layout

- `nuclei/` — nuclei templates
- `xray/` — xray POC rules
- `notes/` — tuning and false-positive notes

## Template conventions

- **Naming:** lowercase, hyphen-separated, descriptive of the check (product + issue type), e.g. `example-product-default-login.yaml`. No vague names like `test1.yaml`.
- **Validation:** every template is run against a local lab or intentionally vulnerable test instance before it lands here; the commit or accompanying note says what it was validated against. A template that only "looks right" does not get committed.
- **False positives:** if a template is known to false-positive in some conditions, that is written in the template description or a note in `notes/` — including what a true positive looks like versus the false alarm.
- **Attribution:** templates based on public research credit the original source (advisory, blog post, or CVE reference) in the template metadata. If I could not verify the source, the template says so.
- **Severity:** rated by realistic impact in a typical deployment, not by worst-case chaining.

## License

MIT — see [LICENSE](LICENSE). Templates are provided as-is for authorized testing and defensive research; you are responsible for how you use them.

See [SECURITY.md](SECURITY.md) for how to report sensitive issues.
