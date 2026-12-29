# How the two proofs of concept compare

Status: draft, incomplete — covers what is known as of 2026-12-28.

Two proofs of concept (PoCs) explore the documentation stack proposed in [community RFC #1642](https://github.com/cloudfoundry/community/pull/1642). This page describes what each one covers, and what one shows that the other does not. It makes no choice.

- **The concept tests:** [norman-abramovitz/cf-docs-rfc-proposal](https://github.com/norman-abramovitz/cf-docs-rfc-proposal/tree/04fd741a104bed100f39fea77fcd2324e49c846f), at commit 04fd741. They ask how each candidate tool handles the content that is hardest to convert.
- **The Docusaurus site:** [johha/cf-docs-new](https://github.com/johha/cf-docs-new/tree/9a4820b6aecfb474343fc9408e888d7c50470076), at commit 9a4820b, by johha and Pascal Zimmermann. It shows what the documentation looks like as a Docusaurus site ([live site](https://johha.github.io/cf-docs-new/concepts/roles/)).

## What each one covers

| | Concept tests | Docusaurus site |
|---|---|---|
| Tools | Docusaurus, Zensical, Starlight, and Antora in full; Eleventy, Sphinx with MyST, and Middleman without Bookbinder as small probes | Docusaurus |
| Content | 30 source files, chosen because they are hard to convert | The whole Concepts section (41 source files) and a few other pages. Most other sections are placeholders. |
| Conversion | By hand, with the rules written down for each tool | By script, with tests for the script |
| Checks | Each converted page is compared with the published page | Script tests, and a build that stops on broken links |
| Search | Not tested | Works, with a local index |
| Navigation | Small test sites | A sidebar with the structure of the published site |

## The Docusaurus site next to the published pages

On 2026-12-28, 29 converted pages of the live site were compared with the same pages on `docs.cloudfoundry.org`: 28 from the Concepts section and one from the administrator guide.

What is the same:

- All 29 pages have the same headings, in the same order.
- All 43 tables are present.
- The wording matches, apart from the differences below and small changes in spacing and note titles.
- In the Concepts section, 221 of the 227 named link targets are kept.

What is different, and what the concept tests found on the same point:

| Subject | Docusaurus site | Concept tests |
|---------|-----------------|---------------|
| Formatting inside notes | The script removes HTML tags inside a note. The Concepts notes lose 5 links and 11 pieces of code formatting. | [Notes](https://github.com/norman-abramovitz/cf-docs-rfc-proposal/blob/04fd741a104bed100f39fea77fcd2324e49c846f/concepts/notes/results.md): all 16 test notes keep their links and code in every tool. |
| Variables that hold a Markdown link | The link is shown as text, for example five times on the [HTTP routing page](https://johha.github.io/cf-docs-new/concepts/http-routing/). | [Variables](https://github.com/norman-abramovitz/cf-docs-rfc-proposal/blob/04fd741a104bed100f39fea77fcd2324e49c846f/concepts/variables/results.md): a direct translation has the same result in Docusaurus. Values prepared for the tool are shown correctly. |
| Variables that are not defined | They are left blank and listed in a report. | Variables: a module of about 10 lines makes the build stop and name the variable. |
| Page descriptions for search engines | Some contain variable code, such as `{vars.…}`. | Variables: the converter has to write the value into the page's front matter. |
| Addresses that end in `.html` | Not found, for example `/concepts/roles.html`. | [Cross-repository links](https://github.com/norman-abramovitz/cf-docs-rfc-proposal/blob/04fd741a104bed100f39fea77fcd2324e49c846f/concepts/cross-repo-links/results.md): one setting, `trailingSlash: false`, keeps them. |

Each of these differences comes from the conversion script or a site setting. The concept tests handle all five in Docusaurus.

## What each one adds

- **Only the concept tests** compare tools. The Docusaurus site starts from Docusaurus, which the RFC recommends.
- **Only the Docusaurus site** has a working converter, search, and navigation for a whole section. The concept tests plan a conversion tool, `cf-docs-migrate`, that is [not written yet](https://github.com/norman-abramovitz/cf-docs-rfc-proposal/blob/04fd741a104bed100f39fea77fcd2324e49c846f/concepts/README.md). Their written rules and page checks could be applied to the converter that exists.

## Not covered by either

- Redirects from the addresses of the current site
- PDF and single-page downloads
- The UAA and CredHub API references

## How the pages were compared

The main text of each page was taken from both live sites. Headings, tables, named link targets, and words were then compared. Navigation, page footers, and styling were left out. The numbers for notes compare the [Concepts source](https://github.com/cloudfoundry/docs-cloudfoundry-concepts/tree/97e0d0b25f059c06edd25e30355d26eb93dc560a) with the converted files. The placeholder pages were not counted.
