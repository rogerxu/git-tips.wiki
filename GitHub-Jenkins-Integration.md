## Jenkins

### [GitHub pull request builder plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+pull+request+builder+plugin)

Go to "Manage Jenkins" > "Configure System" > "GitHub pull requests builder" section.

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

## GitHub