# Vulner — Network Vulnerability Scanner (ZX301)

A Bash tool that scans a network range, checks for weak SSH credentials, and cross-references discovered CVEs against local exploit databases — built for a penetration testing course.

## What it does

1. Takes a network range (e.g. `10.0.2.0/24`) and an output folder name as input, with basic input validation.
2. Offers two scan levels:
   - **Basic** — `nmap -sS -sU -sV` (service/version detection)
   - **Full** — adds `--script vuln` for vulnerability-script scanning
3. Attempts SSH login with a small built-in list of common weak usernames/passwords via `hydra`.
4. On the full scan, extracts any CVE identifiers found in the scan output and looks each one up with `searchsploit`.
5. Zips all output into a single archive and offers an optional keyword search across the results.

## Example run

Ran against `10.0.2.0/24` with the full scan option:
- Found 2 live devices with open ports and service info.
- The weak-SSH-credential check against my own test IP correctly failed (no SSH service running there), confirming the check behaves as expected when the target isn't vulnerable.
- Generated a `cves.txt` file from any CVE IDs found in the scan output, then queried each against `searchsploit`.
- Final results zipped to `scan_final.zip`.

## Tools used

`bash`, `nmap`, `hydra`, `searchsploit`, `grep`, `zip`

## What I learned

- Chaining multiple security tools together into one workflow: scan → identify CVEs → look up known exploits.
- Parsing tool output with regex (`grep -oE`) to extract structured data (CVE IDs) from unstructured scan results.
- Validating user input (network format, menu choices) before running anything destructive or long-running.
- Reinforced earlier course material by actually seeing the tools work end-to-end rather than in isolation.

## Disclaimer

Built and tested inside an isolated lab network as part of a cybersecurity degree. Only run against systems I owned or controlled.
