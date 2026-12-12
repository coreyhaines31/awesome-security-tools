# Contributing

Thanks for helping keep this list useful. It is for founders, small teams, and developers who need defensive security tools without a dedicated security engineer. Read the criteria below before opening a pull request.

## Inclusion criteria

A tool is listed only if all of these are true:

- The product is live and maintained, with a release, commit, or product update in the last 12 months.
- It has a free plan, an open-source licence, or public pricing on its website. Products that only offer "contact sales" pricing are not listed.
- It is defensive. Exploit kits, malware, command-and-control, and other offensive frameworks are out of scope.
- Scanners and testing tools are listed for checking your own assets only, and the description says so where the tool could be pointed at someone else's.
- The description says where your data goes when it matters: runs locally, self-hosted, or sent to the vendor's cloud.
- Supply-chain and AI-agent tools explain in their documentation how they treat untrusted input, such as third-party packages, MCP servers, prompts, or agent skills.
- There is one entry per product. Different products from the same vendor may each have an entry.

These rules apply to every submission:

- **Disclose any affiliation.** If you work for, own, invest in, or are paid by the vendor, say so in the pull request.
- **No pay-to-list.** Listings cannot be bought, and placement within each category is alphabetical.
- **No affiliate, referral, or tracking links.** Use the vendor's canonical homepage or GitHub repository with no query string (no `ref=`, `utm_`, `via=`, `aff=`, or similar).
- **No marketing claims.** Leave out words like "best", "leading", or "powerful", superlatives, and benchmark or detection-rate claims.

## Pull request format

- Add one tool per pull request.
- Put the entry in the right category, in alphabetical order (case-insensitive, ignoring a leading "The").
- Write the entry on one line in exactly this format:

  ```markdown
  - [Tool Name](https://canonical-url) - One-line neutral description.
  ```

- Keep the description to 14 words or fewer. Start it with a capital letter, end it with a period, and base it on the tool's own website or README.
- Title the pull request `Add <Tool>`, for example `Add Gitleaks`.
- Complete the checklist in the pull request template.

## Checklist

- [ ] One tool in this pull request.
- [ ] The tool is live and has been updated in the last 12 months.
- [ ] It has a free plan, an open-source licence, or public pricing.
- [ ] It is a defensive tool, and any scanner is described for use on your own assets.
- [ ] The description says where data goes (local, self-hosted, or vendor cloud) where it matters.
- [ ] Supply-chain or AI-agent tools document how they handle untrusted input.
- [ ] The link is the canonical homepage or GitHub repository, with no query string or tracking parameters.
- [ ] The entry is in alphabetical order within its category.
- [ ] The description is 14 words or fewer, neutral, starts with a capital letter, and ends with a period.
- [ ] No benchmark, detection-rate, or unverifiable pricing claims.
- [ ] I have disclosed any affiliation with the tool or its vendor.
