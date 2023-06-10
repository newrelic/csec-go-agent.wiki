# Release Checklist
It is important to perform the following steps as a pair so there are two brains watching each step, since there is the potential for a misstep that can be messy to correct after the fact. We also have a policy of not releasing on Friday to avoid missing post-release problems over the weekend.

## Checklist Steps
0. Draft proposed release notes for product manager to review and revise. Use e-mail, IM, a GitHub PR, anything to let them know they need to review and acknowledge. Be sure to check which will be the oldest supported agent release and update the release notes to mention that.

1. Is the agent ready for release?

   - Agent and new functionality have been tested against the production, staging. Make sure testing follows the [AGENT TESTING PIPELINE](https://docs.google.com/document/d/1yvYRJ6HR5Ac8Bc9U_b_AM3MB0b6tSNioydFTCMJqNfU/edit?usp=sharing) document
   - Be sure to save notes somewhere of the results of this testing, this way we can go back and review it later if there is an issue with the release
   - Make sure to update the README.md, and CHANGELOG.md for the work you've done.
     - New integrations should be added to [README.md](https://github.com/newrelic/csec-go-agent#instrumentation-packages)
   - Ensure that any releases of integration packages are noted in the [CHANGELOG.md](https://github.com/newrelic/csec-go-agent/blob/main/Changelog.md)

2. Create, review, and merge a commit into the `dev` branch with these version changes:

   - Change the CollectorVersion and BuildNumber in [config.go](https://github.com/newrelic/csec-go-agent/blob/main/internal/security_utils/config.go)
   - Add a new section header to the top of [CHANGELOG.md](https://github.com/newrelic/csec-go-agent/blob/main/Changelog.md)

3. Open a pull request from the `dev` branch into `main`
   - Use this format for the name: "Release 0.1.1"
   - Ensure that the tests all pass
   - Merge the PR into `master`

4. Once the version change has been merged, tag the commit with the prefix "v"
   - Example: `git tag v1.0.0 9191db2`
   - If a new integration package was released or if one was updated, tag it as well: `git tag instrumentation/csec_mongodb_mongo/v0.1.0`

5. Push the release tag
   - Example: `git push --tags`

6. Add the release notes to the GitHub release. Go to [Releases > Draft a new release](https://github.com/newrelic/csec-go-agent/releases/new), put in the release notes, and mark it with the tag for the release.

7. Close all public PRs that have just been released!

8. Announce the release in the #help-iast room.

9. Update csec-security-agent version in [nrsecurityagent](https://github.com/newrelic/go-agent/blob/nrsecurityagent/v3/integrations/nrsecurityagent/go.mod#L6) integration package and publish a [new release](https://github.com/newrelic/go-agent/wiki/Release-Checklist) for nrsecurityagent