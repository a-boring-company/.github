# .github

Shared GitHub workflows for a-boring-company repositories.

The [workflows](.github/workflows) pin each third-party action to a commit, with its version in a comment, so a moved upstream tag cannot change what runs with a calling repository's permissions.
[Dependabot](.github/dependabot.yml) proposes updates to those pins.
