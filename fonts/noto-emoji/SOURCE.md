# Noto Emoji 3.002

The one-colour family, not Noto Color Emoji.

- Source: https://github.com/google/fonts/tree/8b0a1d0f5983c89bc2b93f1b5fb55f9e252744b5/ofl/notoemoji
  (`NotoEmoji[wght].ttf`, version 3.002, sha256
  `de6c18832938afc99caf132b39d6a30a19bac7f2e812e28db2535b4608d27551`)
- Files: NotoEmoji-Regular.ttf
- Licence: SIL OFL 1.1 (`OFL.txt`), with no Reserved Font Name

Upstream has only a variable font (`wght` 300 to 700).
`NotoEmoji-Regular.ttf` is its static instance at weight 400, made with
fonttools 4.69.1:

    fonttools varLib.instancer 'NotoEmoji[wght].ttf' wght=400 --no-recalc-timestamp -o NotoEmoji-Regular.ttf

sha256 `1ada997ccb67bf2404828e25528e5257d6db10c80287e77684abf6737a5d198f`.
Its glyphs, names and version are upstream's.
