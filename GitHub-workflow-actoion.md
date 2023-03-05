GitHub workflow Action

try Github Actions locally:

install using this command:

```
curl -s https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash
```
GitHub [automatically provides](https://docs.github.com/en/actions/security-guides/automatic-token-authentication#about-the-github_token-secret) a GITHUB_TOKEN secret when running workflows inside GitHub.
```
act -s GITHUB_TOKEN=[insert token or leave blank and omit equals for secure input]
```
refrences:

[https://github.com/nektos/act](https://github.com/nektos/act)