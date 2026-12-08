# homebrew-orzgeeker

Homebrew tap for OrzGeeker

```bash
brew tap orzgeeker/core
```

## Migrated to PyPI

`orztinypng` is no longer a Homebrew formula: the Swift edition was retired in
`0.1.0`, install the Python package instead.

```bash
brew uninstall orztinypng 2>/dev/null || true
python3 -m pip install --upgrade OrzTinyPNG
```

See <https://github.com/OrzGeeker/OrzTinyPNG>.

## reference

- [A Step by Step Guide to Create a homebrew tap](https://betterprogramming.pub/a-step-by-step-guide-to-create-homebrew-taps-from-github-repos-f33d3755ba74)
- [Formula Cookbook](https://docs.brew.sh/Formula-Cookbook)
