# Organization shell audit

Audit date: 2026-07-22

The account inventory contains 318 organizations. This audit found 66 organizations whose active, non-fork repositories are limited to `.github`, `www`, `docs`, `logo`, `identity`, `roadmap`, `strategy` or `marketing`. These organizations may be valid product brands, but they currently expose no active implementation repository.

The result is a review queue, not an automatic deletion list. Organization and domain ownership may still justify retaining a site-only organization.

## Priority A: stale shells

These 16 organizations have no qualifying implementation repository and their newest active repository was last pushed in 2022 or earlier:

- `airscanning`
- `bash-tool`
- `dartfunc`
- `denofunc`
- `golang-func`
- `groovyfunc`
- `luafunc`
- `mikrouslugi`
- `nightly-pl`
- `oauth-pl`
- `rubyfunc`
- `rustfunc`
- `serwery-de`
- `subscription-pl`
- `tsfunc`
- `webrepl`

Recommended review: confirm domain/brand retention, archive obsolete repositories, and move reusable content to a canonical product or language-tool organization before retiring the shell.

## Priority B: brand-only organizations

These 40 organizations were updated after 2022 but still contain only brand, website or planning repositories:

- `adventcalendar-pl`, `anonimizacja`, `biotlab`, `censura-pl`
- `cotutorial`, `dialogmap`, `dialogpath`, `dialogschema`, `dialogstory`, `dialogware-pl`
- `dobryemail`, `edichat`, `edukacjadomowa`, `forties-plus`, `hypermaton`
- `medianon-com`, `microunicorns`, `mikrobiolog-pl`, `movamix`, `multidoo`, `nanofrontend`
- `organicam`, `publishing-pl`, `rectenna-net`, `redialog`, `researcher-pl`, `rezydent-de`
- `saasisking`, `semisos-com`, `spekulacja`, `straznik24`, `surveilcamera`, `telerobot-pl`
- `text2code`, `vikipay`, `visiocrypt`, `visionicam`, `viziocity`, `viziohouse`, `viziomarket`

Recommended review: mark each as `brand-only`, link its canonical implementation repository, or consolidate common identity/documentation templates. Do not move unrelated branded websites into `digitaltwin-run`.

## Priority C: recently active landing organizations

These 10 site-only organizations were updated in 2025 or 2026 and should generally be retained while active, but their profile should state where the implementation lives:

- `camerainspect`
- `codereview-pl`
- `grtsp`
- `ipcameratest`
- `mikroporada`
- `movakid`
- `nogomap`
- `printermat`
- `rtap`
- `telmedo`

## Exit criteria

A shell leaves this review queue when at least one condition holds:

1. its profile identifies a canonical implementation repository;
2. it is explicitly classified as a maintained brand/landing organization;
3. its reusable content is moved and obsolete repositories are archived;
4. an implementation repository is restored with an owner, description and maintenance status.
