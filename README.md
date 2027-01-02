# `con/spectus` (Data Template)

Template for all `con/spectus` data repositories.

A data repository records the GitHub Actions workflow runs of the repositories you choose, every hour.
The [web page of spectus](https://CodyCBakerPhD.github.io/spectus/) shows them.

## Setup

1. **[Use this template](https://github.com/CodyCBakerPhD/spectus-template/generate)** to create a public repository, preferably called `conspectus-data`.
   It has to be public, since the page reads it without a token.
2. Run **Scan workflow runs** once from its Actions tab.
   This records the last 90 days of runs of your public repositories, which can take a few scans if you have many.
3. Enter the repository in the [settings of the page](https://CodyCBakerPhD.github.io/spectus/?tab=figure), which your browser remembers.
   To show it to somebody else, send them `https://CodyCBakerPhD.github.io/spectus/?source=YOUR-NAME/conspectus-data`.

From then on, it scans every hour.

The button also copies four files that only the template itself needs.
You can delete them: `AGENTS.md`, `copier.yml`, `.pre-commit-config.yaml`, and `.github/workflows/template.yml`.

### Choosing the repositories

The first scan starts a branch named `config`, whose only file is `config.json`.
Change it there to record other organizations and repositories:

```json
{
    "organizations": [
        "dandi"
    ],
    "repositories": [
        "con/spectus"
    ]
}
```

`Validate config` checks each pull request into that branch, and the branch itself every day.
To check it on your own computer first:

```bash
uvx --from con-spectus conspectus validate-config config.json
```

### A token of your own

This is optional.
The workflow's own token is allowed 1,000 REST requests an hour, of which a scan spends one or more per repository.
With a personal access token it is 5,000, and repositories without new runs cost nothing.
Add one if you record hundreds of repositories:

1. [Generate a new **classic** token](https://github.com/settings/tokens/new?description=spectus%20scan).
2. **Select no scopes at all.** Without any, a classic token can read public information and nothing else, which is all that the scan needs.
3. Choose an expiration. Once it has expired, scans fail with `401` until it is replaced.
4. Where an organization enforces SAML single sign-on, click **Configure SSO** next to the token and authorize it.
5. Add the token [as a repository secret](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) named `SPECTUS_TOKEN`.

A fine-grained token will not do: GitHub [does not support them](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#fine-grained-personal-access-tokens-limitations) for check runs, which is where the times of a run's jobs come from.

If GitHub refuses a token something, the summary of the scan says what.
The runs in question are looked up again by later scans, for up to 35 days, so nothing is lost if the token is replaced by then.

### Keeping schedules alive

This is optional as well.
GitHub turns scheduled workflows off in public repositories after 60 days without activity, and little says so.
With a token that may change workflows, the scan keeps them on in all public repositories that you can push to, once a week, and the page shows when each was last pinged.

Add that token [as a repository secret](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) named `KEEPALIVE_TOKEN`.
Which one it takes, and what is done with it, is described in [spectus-scan](https://github.com/CodyCBakerPhD/spectus-scan/blob/main/docs/keepalive.md#the-token).

## Branches

- `main`: the workflows, which call [spectus-scan](https://github.com/CodyCBakerPhD/spectus-scan)
- `config`: which repositories to scan
- `data`: the records, `data/{owner}/{repository}/{YYYYMM}.jsonl` and `keepalive/{YYYYMM}.jsonl`, which are only ever added to
- `viewer`: the same records in the form that the web page reads, replaced after every scan

What is recorded, and how, is described in [spectus-scan](https://github.com/CodyCBakerPhD/spectus-scan/blob/main/docs/workflow_runs.md).

## Updates

- **The scanner:** Dependabot opens a pull request for each new version. Merge it.
  If the first number of the version changed, update the files of this template as well, since they have changed with it.
- **The files of this template**, which rarely change: run [Copier](https://copier.readthedocs.io) in a clone, look at what it changed with `git diff`, and commit that.

  ```bash
  uvx copier update
  ```

  It keeps your README, and your own changes to the other files where it can, such as another time of the scan.
  Where it cannot, it marks both versions with `<<<<<<<` and `>>>>>>>`. If that is the version of the scanner, keep the higher one, and remove the marks before you commit.
