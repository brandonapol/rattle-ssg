# rattle-ssg

A static site generator written in [Rattle](https://github.com/anthropics/rattle), Anthropic's Rust-like language with machine-checked proofs.
It turns a folder of plain text files into plain HTML. [birchwood.lol](https://birchwood.lol) is what it was made for.

```sh
bin/rattle_ssg SOURCE DESTINATION
```

`bin/rattle_ssg` is a prebuilt static executable for x86-64 Linux, on a processor with AVX2. `DESTINATION` must not exist yet.

## Content

| Path in `SOURCE` | Contents |
|---|---|
| `site.txt` | Settings, one `key: value` per line |
| `home.txt` | The home page: paragraphs separated by blank lines, `[label](target)` links, and an optional `image: alt text \| /path` |
| `<collection>/*.txt` | One page each, in filename order |
| `static/` | Files that are copied as they are |

The settings are `title`, `brand`, `collection`, `heading`, `back` and `copyright`, which are required, `icon`, which is optional,
and `stylesheet`, `script`, `nav` and `footer`, which can repeat. `nav` and `footer` take `label | target`.

An entry of the collection has a title, and then sections whose lines each become a paragraph:

```
title: Toast

## Ingredients
2 slices of bread

## Instructions
1. Toast the bread.
```

This writes a home page, a page that lists the collection, a page for each entry, and `404.html`. Each page is a folder with
an `index.html`, so its URL works on a static host such as GitHub Pages.

## What is proved

The build fails unless AnTT, Rattle's proof checker, accepts all of these.

- **Escaping.** `markup` is the only way that the program makes HTML. Its text and attribute values equal the escaped input,
  and [`Safety.antt`](markup/proofs/Safety.antt) proves that escaped text never contains `<`, `>`, `"` or `'`.
- **Tags.** An element is exactly its opening tag, its children and its closing tag.
- **Folder names.** A `Segment` from `paths` is never empty, `.` or `..`, and has no `/` or NUL. Its URL is percent-encoded as
  [the specification](paths/specs/Lib.antt) says.
- **Memory safety.** This covers the whole program.

## What isn't proved

- The program checks for dead links in `site.txt` and `home.txt`, and for two outputs with one path, and stops with an error.
  Those are ordinary run-time checks, with no proof that they are right.
- Nothing is proved about how the text files are parsed, how the pages are laid out, or whether the HTML is valid.
- Link targets are escaped, and the only kinds accepted are the site's own paths and `https:`, `http:` and `mailto:`. That is a
  run-time check too, so treat the content as your own and not as untrusted input.
- The program can still panic, or run out of memory.
- Rattle is an unaudited research preview that its authors say not to use in production, and
  [its threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) lists what it trusts.

## Building

Clone Rattle beside this repository and bootstrap its compiler as [its README](https://github.com/anthropics/rattle/blob/main/rattle/README.md) describes,
which takes hours. `bin/rattle_ssg` was built with Rattle `3237c1496bb7`, by the compiler from stage 2 of the bootstrap.

```sh
bazel build //markup //paths //cli:rattle_ssg
install -m 755 bazel-bin/cli/rattle_ssg bin/rattle_ssg
```

The executable contains parts of Rattle's standard library, which is under the Apache License 2.0. See
[`bin/LICENSE-RATTLE`](bin/LICENSE-RATTLE) and [`bin/NOTICE-RATTLE`](bin/NOTICE-RATTLE).
