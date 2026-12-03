# Setup Python

Wrapper around actions/setup-python that also supports runners where the upstream action doesn't work.

- GitHub-hosted and Blacksmith runners use upstream actions/setup-python.
  On Blacksmith, the action falls back to pyenv if upstream has no build of the requested version.
- Other self-hosted runners and container jobs build Python with [pyenv](https://github.com/pyenv/pyenv).
  The `cache` and `architecture` inputs are ignored there.
  pyenv is fetched from its `master` branch; set `pyenv-ref` to a tag or commit to pin it.
- `force-pyenv: true` uses pyenv everywhere.

Note that the mac runners must be running with native GitHub Actions runner code, NOT the `arch` flag workaround.
Setting `allow-prerelease` to `true` will allow alpha, beta, and RC versions.
This is only usable when specifying just major and minor versions.
If you specify a patch version prereleases must not be allowed.

```yaml
- uses: Chia-Network/actions/setup-python@main
  with:
    python-version: "3.10"
    allow-prerelease: true
```
