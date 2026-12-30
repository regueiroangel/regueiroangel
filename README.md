<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/name-dark.svg">
  <img src="assets/name-light.svg" alt="Ángel Regueiro" width="560">
</picture>

I study artificial intelligence at the University of A Coruña, in Galicia. I write fast native tools in [Blood](https://github.com/anomalyco/blood), and I fix bugs and slow paths in open-source projects.

[regueiroangel.tech](https://regueiroangel.tech)

## Projects

The first three are written in Blood and named to match: an artery, a bloodletting blade and a warm-blooded fish.

**[arteria](https://github.com/regueiroangel/arteria)**<br>Motion graphics for agents: one JSON file in, one MP4 out. It renders a five-second 1080p60 scene in 1.7 s on a laptop CPU, where Remotion takes 8.0 s.

**[fleam](https://github.com/regueiroangel/fleam)**<br>An SVG optimizer. Its output matches SVGO byte for byte on a corpus of 1,293 files, and it is 21 times faster on one thread. A command, and a WebAssembly package with the same `optimize()`.

**[opah](https://github.com/regueiroangel/opah)**<br>A file manager with previews, tags and a dock, drawn on the graphics card without a toolkit. A port of [rustyfiles](https://github.com/gelenmedya/rustyfiles) from Rust.

**[true-pr](https://github.com/regueiroangel/true-pr)**<br>Personal records per gym for Hevy users, and which ones you can beat today. TypeScript, live at [truepr.regueiroangel.tech](https://truepr.regueiroangel.tech).

**[oneplus7-postmarketos](https://github.com/regueiroangel/oneplus7-postmarketos)**<br>Mainline Linux on a OnePlus 7, used as a headless server around the clock. Device tree, charger patches and Wi-Fi firmware notes.

## Merged in other projects

| Project | Change |
| :-- | :-- |
| **mruby**<br>C | [Emptying a hash with `shift` takes linear time](https://github.com/mruby/mruby/pull/8300): 100,000 entries in 18 ms, not 1.4 s<br>[`Rational(a, b)` stays exact with a float operand](https://github.com/mruby/mruby/pull/8299) |
| **brotli**<br>Go | [Decoding takes 11 to 21% less time](https://github.com/andybalholm/brotli/pull/94) |
| **Rhai**<br>Rust | [`is_def_var` and `is_def_fn` accept a name held in a variable in the VM](https://github.com/rhaiscript/rhai/pull/1305) |
| **IronCalc**<br>Rust | [`BESSELI` and `BESSELK` are accurate for all arguments](https://github.com/ironcalc/IronCalc/pull/2054) |
| **Contour**<br>C++ | [The cursor stays within the margins in origin mode](https://github.com/contour-terminal/contour/pull/2458)<br>[Mouse events report Alt, releases and urxvt buttons correctly](https://github.com/contour-terminal/contour/pull/2457) |
| **cssnano**<br>JavaScript | [Color mixes keep their `none` components and hues](https://github.com/cssnano/cssnano/pull/2184)<br>[Rules around a stray semicolon stay valid](https://github.com/cssnano/cssnano/pull/2183) |
| **htmlparser2**<br>TypeScript | [Only `-->` closes a comment in XML mode](https://github.com/fb55/htmlparser2/pull/2656) |
| **cli_helpers**<br>Python | [Styled tables print faster](https://github.com/dbcli/cli_helpers/pull/182): 10,000 rows of CSV in 47 ms, not 88 ms |

[All merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aregueiroangel+-user%3Aregueiroangel&type=pullrequests) and [all repositories](https://github.com/regueiroangel?tab=repositories)
