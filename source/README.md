# Source register

- current.json identifies the admitted public feed and exact original receipt.
  snapshots/<sha256>.json preserves the downloaded bytes.
- github-organisations/<sha256>.json stores the allowlisted repository metadata
  from the public GitHub REST organisation listing. The `github-organisation`
  supplement in current.json records the endpoint, retrieval date, byte count
  and SHA-256 of those canonical JSON bytes. The first `gds-dtx` observation on
  1 December 2026 contains 35 public repositories, including 2 archived
  repositories and 1 fork.
- security-helper-inventory.json records the dated review of nine public
  repositories, workflow/manifests and open issues on 28 October 2026.
  Titles are verbatim identifiers; bodies/contact details are not republished.
- upstream/ contains attributed public source evidence, never executed here.
- sbom-review/ contains the public quality summary and one small SPDX example,
  each with URL, retrieval date and SHA-256. A sample cannot establish estate
  coverage, applicability or vulnerability status.

The community feed supplies the primary catalogue records. The public
`gds-dtx` inventory fills gaps by case-insensitive GitHub repository URL.
When both sources list a repository, the catalogue uses the community row
and its evidence, including any reported SBOM path. GitHub code, issue bodies
and the community resources website sit outside this intake.
The issue inventory is a dated review, not a live mirror or a statement that
there are no private security reports. See LICENSE_DECISIONS.md.

- contributors-inventory.json is a dated credits review of the nine community
  repositories, including automation and inherited fork history.
- current.json supplements bind the public SBOM quality report used for facets.
- history/index.json and content-addressed history/observations/ files are
  maintained on the separate history-data branch. They retain public handles,
  account types and counts, not emails. The release includes exactly the
  observations used in its build, including pending and unavailable states.
