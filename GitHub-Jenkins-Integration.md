## Resources

- [GitHub and Jenkins integration](http://jakubstas.com/github-and-jenkins-integration)
- [GitHub and Jenkins pull request checking](http://jakubstas.com/github-and-jenkins-pull-request-checking)

## Jenkins

### [GitHub pull request builder plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+pull+request+builder+plugin)

[Setup Jenkins GitHub pull request builder plugin · gitbucket/gitbucket Wiki](https://github.com/gitbucket/gitbucket/wiki/Setup-Jenkins-GitHub-pull-request-builder-plugin)

#### Configuration

Go to "Manage Jenkins" > "Configure System" > "GitHub Pull Request Builder" section.

- GitHub Auth
  - GitHub Server API URL: https://api.github.com
  - Credentials: some text (github.com)
- [x] Use comments to report results when updating commit status fails
- [x] Use comments to report intermediate phases: triggered et al
- Admin list: rogerxu
- Crontab line: `H/5 * * * *`
- Application Setup
  - Update commit status during build
    - Commit Status Context: `jenkins`

### Jenkins Job

#### General

- GitHub project
  - Project url: `https://github.com/rogerxu/helloworld/`

#### Source Code Management

- Git
  - Repositories
    - Repository URL: `https://github.com/rogerxu/helloworld.git`
    - Credentials: `- none -`
    - Name: `origin`
    - Refspec: `+refs/pull/*:refs/remotes/origin/pr/*`
  - Branches to build
    - Branch Specifier (blank for 'any'): `${sha1}`

#### Build Triggers

- [x] GitHub Pull Requests Builder
  - GitHub API credentials: `https://api.github.com : roger connection`
  - Admin list: `rogerxu`
  - [ ] Use github hooks for build triggering
  - Crontab line: `H/5 * * * *`
  - Whitelist Target Branches: `master`

## GitHub