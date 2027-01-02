# Agent instructions

These are for [spectus-template](https://github.com/CodyCBakerPhD/spectus-template) itself. In a repository made from it, they do not apply: leave `_commit` alone there, and delete this file.

- Always run `pre-commit` before committing and pushing changes
- This is both what GitHub's "Use this template" copies and a [Copier](https://copier.readthedocs.io) template. The button copies every file as it is, so nothing here may need to be filled in
- Raise `_commit` in `.copier-answers.yml` when anything that copies get is changed, or `copier.yml` is. Only released changes reach them through `copier update`
- Never publish a release, or have a workflow do so: that is always the maintainer's to press. Merging only updates the draft release that `template.yml` keeps
- List a new file that only the template itself needs in `copier.yml` and in `OWN_FILES` of `.github/workflows/template.yml`
- Keep a line that never changes on either side of each `uses:` line in the workflows: Dependabot raises the version there in every copy, and a change right beside it would make `copier update` leave a conflict
- Keep the workflows as short as they can be: what they do belongs in [spectus-scan](https://github.com/CodyCBakerPhD/spectus-scan), whose new versions Dependabot brings to every copy
- There is no changelog here: what a change enables goes into the `CHANGELOG.md` of [spectus](https://github.com/CodyCBakerPhD/spectus), with the pull request there that shows it
- PR titles should be human-readable and in the past tense; they should NOT use conventional commit style
- Use American English spelling everywhere (code, comments, and PR descriptions): "normalize" not "normalise", "color" not "colour", "behavior" not "behaviour"
