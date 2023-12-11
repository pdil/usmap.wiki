These are the steps to follow when releasing a new version of the package to CRAN:

#### 1. Check reverse dependencies

- `> revdepcheck::revdep_reset()`
- `> revdepcheck::revdep_check()`

#### 2. Update `cran-comments.md`

- Update version numbers (ubuntu, R, etc)
- Update reverse dependencies list
- Update R CMD check results
- Add any important things for CRAN to consider when reviewing the package (if necessary)
- Add explanations for WARNINGS or NOTES (if necessary)

#### 3. Update `NEWS.md`

- Ensure all release notes are included and accurate (with associated GitHub issue linked if applicable)
- Update version number

#### 4. Update `DESCRIPTION`

- Update version number
- Ensure description and metadata is accurate

#### 5. Spellcheck

- `> devtools::spell_check()`
- Fix any misspelled words (note some results may be false positives and can be ignored)

#### 6. Commit all changes for release

- Commit message should be `Prepare for x.x.x release`
- Ensure all GitHub Actions workflows pass

#### 7. Release package

- `> devtools::release()`
- Follow all release steps
- If any issues are encountered make and commit appropriate changes and re-run `devtools::release()`

#### 8. Post-approval Items

After the package is accepted and published on CRAN:
- Add git tag named `vx.x.x` where `x.x.x` is latest version
- Create GitHub release page for tag with release notes from `NEWS.md`
- Update `DESCRIPTION` and `NEWS.md` versions to `x.x.x.9999`
- Add release date of latest version to `NEWS.md`
    - Example `Released Monday, February 31, 2020.`
- Commit changes with message `Prepare for next release`
- ⚠️ Note: do NOT commit `CRAN_SUBMISSION` file


