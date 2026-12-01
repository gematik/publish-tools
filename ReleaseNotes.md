<img align="right" width="250" height="47" alt="gematik GmbH" src="img/Gematik_Logo_Flag_With_Background.png"/> <br/>

# Release Notes FHIR Publish Tools

## Release 0.5.0

* Add a “Historie” link next to each IG title in the package overview, pointing to `history.html` under the guide’s canonical URL
* Hide the history link for packages that contain multiple IGs in the same version

## Release 0.4.0

* Redesign the IG overview and publication history with responsive layouts and gematik branding
* Group packages by shared namespace and display all IGs belonging to the same package version
* Show the latest package version in the IG overview, with older versions expandable
* List current releases and CI builds, published IGs by sequence and prereleases in separate history tables
* Distinguish Release Candidates and Ballots, prioritizing explicit version markers over publication metadata
* Exclude Release Candidates and Ballots from the current release selection in the publication history
* Preserve multiple IGs per package version when updating the registry
* Sort version numbers numerically, including prerelease identifiers
* Add a footer with copyright and the page generation timestamp in the Europe/Berlin time zone

## Release 0.3.7

* Fix information handling for first IG publications

## Release 0.3.6

* Fix templates not being added to the package

## Release 0.3.5

* Set correct title in package feed; should be `<package>#<version>`

## Release 0.3.4

* Fix setting `current` in `package-list.json` if a CI build entry is already present
* More verbose during mirgation
* Remove optional field from ImplementationGuide model

## Release 0.3.3

* Fix handling of publishing of non-first IGs

## Release 0.3.2

* Remove not migrated files
* Added Docker Image

## Release 0.3.1

* Only migrate `.json` and `.html` files

## Release 0.3.0

* Generate `package-list.json` that allows IG Publisher to create comparisons
* Switch from `ig_list.json` to `package-list.json` as history storage

## Release 0.2.1

* Bumped version number for testing

## Release 0.2.0

* Add `version` command to get the tools version
