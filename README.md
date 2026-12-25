# semver

Reads, orders and selects versions written as [Semantic Versioning 2.0.0](https://semver.org)
defines them, with the ranges npm uses.

- `Parse` reads a version, or says which part of it is wrong. `New` makes a release from its three
  numbers, and `Text` writes a version back.
- `Compare` orders two versions by precedence. Build metadata does not count.
- `NextMajor`, `NextMinor` and `NextPatch` return the release that follows. After a pre-release
  comes its own release.
- `ParseRange` reads a range: `^1.2.3`, `~1.2`, `>=1.2.0 <2.0.0`, `1.x`, `1.2 - 1.4` and
  alternatives joined by `||`. `Accepts` tells whether a version is in it. A pre-release is in a
  range only when a bound names a pre-release of the same three numbers.

Each number of a version fits in 64 bits. Numeric pre-release identifiers can be longer.

## Use

```
dependency semver ^0.1.0 registry foundation
```

```foundation
import semver

fn supported(found String) bool {
    const version = semver.Parse(found) else {
        return false
    }
    const range = semver.ParseRange("^1.4.0 || ^2.0.0") else {
        return false
    }
    var wanted = range
    wanted.Accepts(version)
}
```

The test vectors come from node-semver: `npm install semver && node main.mjs` in `gen/` prints
them.

## License

MIT OR Apache-2.0.
