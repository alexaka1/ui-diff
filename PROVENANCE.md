# Source and license history

Murat Alpay originally published ui-diff at `github.com/imuratalpay/ui-diff`.
On December 17, 2026, the original repository was no longer publicly accessible.
This repository was forked from [arthrod/ui-diff](https://github.com/arthrod/ui-diff),
whose main branch matched the commit and skill directory recorded by the Skills CLI
for the original repository.

## Preserved Git history

- **November 18, 2026** — Murat Alpay added the [MIT license](https://github.com/alexaka1/ui-diff/blob/f30818ad03d65a31c6f780b160289d1d460c9734/LICENSE)
  in [`f30818a`](https://github.com/alexaka1/ui-diff/commit/f30818ad03d65a31c6f780b160289d1d460c9734).
- **November 23, 2026** — The original [`v2.1.0` release](https://github.com/alexaka1/ui-diff/commit/1b6d486abac2123ee10cfe267a802ab8f7ccad87)
  was followed by [`66454fb`](https://github.com/alexaka1/ui-diff/commit/66454fbd858291ea678ac5230464210dce7c8f5f),
  which changed only the skill description. The signed tag `upstream-v2.1.0` marks
  that second commit, the exact snapshot imported here.

The [root license](LICENSE) is unchanged from the commit that added it.
The [copy in the skill directory](skills/ui-diff/LICENSE) travels with installations
that include only that directory.

The license commit is unsigned. The imported snapshot has a valid SSH signature
with fingerprint `SHA256:/ZGdxqU+YWGLYEplYKh2c36jVXjB1wQzjGRo7qwO46I`.
GitHub reported `unknown_key` at import, so the signature alone cannot establish
the signer’s identity. The signed tag records this fork’s choice of snapshot.

## Verify from a clone

Run these commands from the repository root with tags fetched. The ancestry and
license comparisons exit successfully without output. The tree ID identifies the
skill directory before the license copy was added.

```sh
git tag -v upstream-v2.1.0
git rev-parse 'upstream-v2.1.0^{commit}'
# 66454fbd858291ea678ac5230464210dce7c8f5f
git merge-base --is-ancestor f30818ad03d65a31c6f780b160289d1d460c9734 upstream-v2.1.0
git rev-parse upstream-v2.1.0:skills/ui-diff
# 0f570dc227f663adebc64bced3b278d1b3fcc32c
git diff --exit-code f30818ad03d65a31c6f780b160289d1d460c9734 HEAD -- LICENSE
cmp LICENSE skills/ui-diff/LICENSE
```

The signing key fingerprint for the tag is
`6CCE 0FF1 520E D481 2449  C503 4053 EF00 C0E7 5C91`.
Signature verification requires the corresponding public key in your GPG keyring.
