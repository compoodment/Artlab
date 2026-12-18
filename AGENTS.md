# Artlab (public)
Artlab's public front: its downloads, changelog, licence, third-party notices and issue tracker. The source code is
private and never goes here. Read README.md first.

Never break:
- Add no source code and no open licence. Third-party notices stay in `notices/`, one file per component.
- History here is public and permanent: no secrets, private paths, machine names or private conversations in files
  or commit messages.
- Release files go out only as GitHub release assets after the maintainer's go. Never move or rewrite a published tag.
- Every download link and SHA-256 in README.md matches the published release assets.

Checks before every push: read the whole diff and commit messages, then run
`gitleaks git --log-opts=origin/main..HEAD .` and the private-word and quote checks of the release process.
