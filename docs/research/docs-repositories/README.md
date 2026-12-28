# Repositories that feed the public documentation

Status: draft, incomplete — covers what is known as of 2026-12-28

This list answers one question: which repositories feed the public Cloud Foundry documentation, which part of the site does each one supply, and how is it published? The proposal to modernize the documentation ([community RFC #1642](https://github.com/cloudfoundry/community/pull/1642)) asks for this list before any content moves. The documentation book, the UAA API reference, and the CredHub API reference are in that proposal's scope. The tutorials, the BOSH documentation, and the Stratos documentation are listed too, because they are also public Cloud Foundry documentation, but the proposal does not mention them.

## Documentation book

The book is everything on `docs.cloudfoundry.org` outside `/api/`. Its content comes from the repositories in [`config.yml`](https://github.com/cloudfoundry/docs-book-cloudfoundry/blob/d35cd6542a669a96a87f73705982c7498246f67e/config.yml#L9-L90). The [pipeline](https://github.com/cloudfoundry/docs-book-cloudfoundry/blob/d35cd6542a669a96a87f73705982c7498246f67e/ci/pipeline.yml) builds the book and deploys it to the staging site after a change to any of them. Someone then starts the production deployment by hand.

The Docs Working Group owns all of these repositories ([charter](https://github.com/cloudfoundry/community/blob/133a9ce4a350d56d8bd1020ffba8083c84d2f566/toc/working-groups/docs.md?plain=1#L52-L64)).

| Repository | URL path | Pages |
|------------|----------|-------|
| [docs-book-cloudfoundry](https://github.com/cloudfoundry/docs-book-cloudfoundry) (this repository) | `/` (home page, navigation, and redirects) | 4 |
| [docs-bbr](https://github.com/cloudfoundry/docs-bbr) | `/bbr/` | 9 |
| [docs-buildpacks](https://github.com/cloudfoundry/docs-buildpacks) | `/buildpacks/` | 62 |
| [docs-cf-admin](https://github.com/cloudfoundry/docs-cf-admin) | `/adminguide/` | 37 |
| [docs-cf-cli](https://github.com/cloudfoundry/docs-cf-cli) | `/cf-cli/` | 8 |
| [docs-cloudfoundry-concepts](https://github.com/cloudfoundry/docs-cloudfoundry-concepts) | `/concepts/` | 29 |
| [docs-credhub](https://github.com/cloudfoundry/docs-credhub) | `/credhub/` | 7 |
| [docs-deploying-cf](https://github.com/cloudfoundry/docs-deploying-cf) | `/deploying/` | 13 |
| [docs-dev-guide](https://github.com/cloudfoundry/docs-dev-guide) | `/devguide/` | 60 |
| [docs-loggregator](https://github.com/cloudfoundry/docs-loggregator) | `/loggregator/` | 9 |
| [docs-running-cf](https://github.com/cloudfoundry/docs-running-cf) | `/running/` | 24 |
| [docs-services](https://github.com/cloudfoundry/docs-services) | `/services/` | 11 |
| [docs-uaa](https://github.com/cloudfoundry/docs-uaa) | `/uaa/` | 7 |

Pages are source files that become a page. Partials, which are included in other pages, are not counted. The twelve content repositories hold 276 pages.

The build also fetches five repositories that supply no content: four `pong_matcher` sample applications and `cf-release`, which is archived. They are listed in `config.yml` as sources for code snippets, but no page includes a snippet from them.

## API references

The API references are built separately from the book. The Foundational Infrastructure Working Group owns these repositories ([CredHub](https://github.com/cloudfoundry/community/blob/133a9ce4a350d56d8bd1020ffba8083c84d2f566/toc/working-groups/foundational-infrastructure.md?plain=1#L75-L78), [UAA](https://github.com/cloudfoundry/community/blob/133a9ce4a350d56d8bd1020ffba8083c84d2f566/toc/working-groups/foundational-infrastructure.md?plain=1#L114)).

| Repository | URL path | What it supplies |
|------------|----------|------------------|
| [uaa](https://github.com/cloudfoundry/uaa) | `/api/uaa/` | The whole reference. The source is on `develop`, and the built pages are committed to [`gh-pages`](https://github.com/cloudfoundry/uaa/tree/9905152374f286695b55c618a781bc41f25dd538). |
| [credhub-api-site](https://github.com/cloudfoundry/credhub-api-site) | `/api/credhub/` | The [script](https://github.com/cloudfoundry/credhub-api-site/blob/a75931e7c93d9ec1c18b3d6477ce75cde9c15e22/scripts/build#L32-L38) that builds the CredHub reference from the next two repositories |
| [credhub](https://github.com/cloudfoundry/credhub) | `/api/credhub/version/main/` | The server API reference, generated from the code |
| [credhub-api-docs](https://github.com/cloudfoundry-incubator/credhub-api-docs), in the `cloudfoundry-incubator` organization | `/api/credhub/version/credhub-cli/` | The command-line reference, written by hand on the `credhub-cli` branch |

- **UAA:** the [pipeline in this repository](https://github.com/cloudfoundry/docs-book-cloudfoundry/blob/d35cd6542a669a96a87f73705982c7498246f67e/ci/pipeline.yml#L312-L350) publishes the `gh-pages` branch. Staging is automatic, and production is started by hand. The branch holds 2,349 files (357 MB), because it keeps the pages of earlier versions.
- **CredHub:** the pipeline in this repository does not publish it.

## Tutorials

The tutorials are at `tutorials.cloudfoundry.org`, a separate site. The Docs Working Group owns these repositories, in the Cloud Foundry Tutorials area of its [charter](https://github.com/cloudfoundry/community/blob/133a9ce4a350d56d8bd1020ffba8083c84d2f566/toc/working-groups/docs.md?plain=1#L66-L97).

| Repository | URL path | Pages |
|------------|----------|-------|
| [tutorials](https://github.com/cloudfoundry/tutorials) | `/` (landing page) | 1 |
| [cf4devs](https://github.com/cloudfoundry/cf4devs) | `/cf4devs/` | 48 |
| [what-is-cf](https://github.com/cloudfoundry/what-is-cf) | `/what-is-cf/` | 6 |
| [intro-to-korifi](https://github.com/cloudfoundry/intro-to-korifi), which is archived | `/korifi/` | 6 |

The landing page is plain HTML. The other three are written in Markdown and built with Hugo. Each repository has a `deploy.sh` script that publishes its part of the site as a Cloud Foundry application. None of them contains a pipeline that runs the script.

The same area includes [edx](https://github.com/cloudfoundry/edx), the source of a course published on edX, and several sample applications.

## BOSH documentation

The BOSH documentation is at `bosh.io/docs`, a separate site. The Foundational Infrastructure Working Group owns these repositories ([site](https://github.com/cloudfoundry/community/blob/133a9ce4a350d56d8bd1020ffba8083c84d2f566/toc/working-groups/foundational-infrastructure.md?plain=1#L323), [content](https://github.com/cloudfoundry/community/blob/133a9ce4a350d56d8bd1020ffba8083c84d2f566/toc/working-groups/foundational-infrastructure.md?plain=1#L341)).

| Repository | URL path | Pages |
|------------|----------|-------|
| [bosh-io-web](https://github.com/cloudfoundry/bosh-io-web) | `/` (redirects to `/docs/`), and the lists of releases and stemcells | None; it is the web application |
| [docs-bosh](https://github.com/cloudfoundry/docs-bosh) | `/docs/` | 223 |
| [bpm-release](https://github.com/cloudfoundry/bpm-release) | `/docs/bpm/` | 7 |

The pages are Markdown, built with MkDocs and the Material theme. The BPM pages come from a Git submodule in `docs-bosh`.

## Stratos documentation

The Stratos documentation is at [cloudfoundry.github.io/stratos](https://cloudfoundry.github.io/stratos/), a separate site. The App Runtime Interfaces Working Group owns the repository ([charter](https://github.com/cloudfoundry/community/blob/133a9ce4a350d56d8bd1020ffba8083c84d2f566/toc/working-groups/app-runtime-interfaces.md?plain=1#L437)).

| Repository | URL path | Pages |
|------------|----------|-------|
| [stratos](https://github.com/cloudfoundry/stratos) | `/stratos/` | 60 |

The pages are Markdown in the `docs` directory, next to the code, and are built with Docusaurus. The site is meant to move to `stratos.cloudfoundry.org` once that address is set up ([workflow](https://github.com/cloudfoundry/stratos/blob/e22395c3cd74d6cd72a8f9a9364050f4bb317639/.github/workflows/website-deploy.yml#L3-L8)).

## Size of the published site

| Part of `docs.cloudfoundry.org` | Size | Files |
|---------------------------------|------|-------|
| Documentation book | 29 MB | 428 |
| UAA API reference, 179 versions | 357 MB | 2,349 |

The book was measured on 2026-12-28 by adding up every file that can be reached from the home page. The UAA reference is the size of its `gh-pages` branch. A new version of it adds about 2.5 MB, and UAA has had 24 to 26 releases a year since 2023, so it grows by about 60 MB a year. The CredHub reference is not included; its main page is 0.3 MB.

For comparison, a site on GitHub Pages can be 1 GB at most, on every GitHub plan ([GitHub documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)).

## Still open

- Who publishes the CredHub API reference, and how.
- Whether the tutorials move with the rest of the documentation, and who publishes them today.
- Where [docs-dotnet-core-tutorial](https://github.com/cloudfoundry/docs-dotnet-core-tutorial) is published. The Docs Working Group owns it, but it is not part of the book and no page in the book links to it.
- Which documentation in other repositories belongs with the public documentation. Pages in the book link to documentation kept with the code, for example in [java-buildpack](https://github.com/cloudfoundry/java-buildpack/tree/main/docs), [uaa](https://github.com/cloudfoundry/uaa/tree/develop/docs), and [cf-networking-release](https://github.com/cloudfoundry/cf-networking-release/tree/develop/docs). The working group that owns each repository decides.
- Which working group knows the subject of each section of the book. [A proposal](section-owners.md) is ready for the working groups to check.
