# Publication checklist

This checklist is for preparing the AI for Academic Productivity repositories for public release. The product repository READMEs are useful documentation references, but they do not replace inspecting the actual plugin packages. No package archive or proprietary source should be published based on this checklist alone.

## Facts verified for this documentation update

- [x] The hub and the public READMEs for Veyra, Nexora, and Voxa were reviewed.
- [x] Those product READMEs describe Veyra as reference formatting/source verification, Nexora as deep research/analysis, and Voxa as personalized English/Vietnamese writing refinement.
- [x] Those READMEs report Claude plugin packages and manifest versions Veyra 1.3.2, Nexora 0.9.0, and Voxa 0.8.0. The package archives and manifests themselves were not independently inspected, so package contents, availability, compatibility, and current versions are not verified here.
- [x] GitHub lists Draft releases at Veyra v1.3.2, Nexora v0.9.0, and Voxa v0.8.0; none of those drafts is a published release. The hub has no published GitHub Releases. Draft metadata does not verify package contents or authorize publication.

## Package and file verification before publication

- [x] Review the hub README and the public READMEs for Veyra, Nexora, and Voxa.
- [ ] Obtain and review the publication blueprint and the exact plugin packages intended for release.
- [ ] Confirm package contents, manifests, versions, supported platforms, installation steps, and any stated checks against the actual packages.
- [ ] Identify generated files, secrets, private data, and third-party material in every proposed public file.
- [ ] Preserve Voxa's existing MIT license and third-party notices if Voxa files are proposed; do not assign licenses to Veyra or Nexora without approval.

## Exact-file approval gates

- [x] This documentation PR is limited to `README.md` and `PUBLICATION_CHECKLIST.md`; it contains no plugin source or downloadable package.
- [ ] Before any proprietary source or downloadable plugin package is published, provide the owner an exact, path-by-path list of every proposed public file, including archives and generated files.
- [ ] Obtain the owner's explicit approval of that exact list. Any change to the proposed paths or file contents requires renewed approval before publication.
- [ ] Keep source-code publication and downloadable-package publication as separate approval decisions when their proposed files differ; approval of this documentation PR does not approve either.
- [ ] Do not change repository visibility, publish a release, or merge this PR as part of package review. Obtain separate owner direction for any such action.
- [ ] Complete relevant package checks and documentation review; report results without implying unrun tests or checks passed.
- [ ] Add installation instructions and platform compatibility details only after they are verified against the package and target platform.

## Current status

Only repository README documentation was available for review; the publication blueprint and actual plugin package files were not provided. Package-specific verification and owner approval remain outstanding. This PR changes documentation only; it does not publish plugin source or archives, create or publish a release, change repository visibility, or merge.
