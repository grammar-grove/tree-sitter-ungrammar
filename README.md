# tree-sitter-ungrammar

[![CI](https://github.com/grammar-grove/tree-sitter-ungrammar/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-ungrammar/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [Ungrammar](https://github.com/rust-analyzer/ungrammar) files, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of
[tree-sitter-grammars/tree-sitter-ungrammar](https://github.com/tree-sitter-grammars/tree-sitter-ungrammar) at commit
`debd26fed283d80456ebafa33a06957b0c52e451`. Upstream history was not carried over, because its tests and examples copy a blog
post that states no license, and the tests here were written anew. The repository is not a fork: do not merge upstream into it.

## Known limitations

- A label binds tighter than `*` and `?`, so `x:B*` parses as a repetition of a label rather than a labeled
  repetition.
- The empty token `''` is an error.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
