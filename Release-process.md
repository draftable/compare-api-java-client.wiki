Instructions assume a correctly configured development environment.

# Preparation

1. Determine the new version number (for subsequent steps).
1. Update `CHANGELOG.md` (review the commit history).
1. Push all commits on `main` and check all builds pass.

# Releasing

1. Update the version number in `compare-api-java-client/pom.xml` (but do not commit).
1. Clean earlier build outputs: `mvn clean`
1. Deploy a new release with Maven: `mvn deploy -D publish -P release`

Consult the [internal documentation](https://draftable.atlassian.net/wiki/spaces/Products/pages/1068498945/Client+Libraries) (Draftable employees only) for credentials suitable for publishing.

# Post-release

1. Increment the version number in `compare-api-java-client/pom.xml` and add a `-SNAPSHOT` suffix.
1. Add a new Git tag corresponding to the release.
1. Fast-forward the `stable` branch to match `main`.
1. Update any internal repositories to use the new version.