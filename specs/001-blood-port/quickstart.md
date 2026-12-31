# Quickstart: Blood port

## Install Blood (once)

Needs macOS 15+ on Apple Silicon with Xcode Command Line Tools, or Linux with
Clang 16+. Read the installer before running it:

```sh
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh -o install.sh
less install.sh && sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

## Run

```sh
cd blood
blood test          # all tests; 19 of them belong to this feature
blood check && blood lint
```

## Look things up

```sh
blood guide language            # offline guide
blood map --sig 'std.*rand*'    # find a std function
blood show --docs std.Ord       # read a definition
```

## Port a chapter

1. Create `blood/<chapter>/`, one `.blood` file per Scala file, same base name.
2. Port top to bottom; mark each deviation with `// Scala: <construct>` and each gap with `// GAP: <feature>`.
3. Write `Avatar_tests.blood` from [contracts/test-map.md](contracts/test-map.md).
4. `blood test`, then `blood check` and `blood lint`.
5. Move the confirmed mappings in [research.md](research.md) from "Open" to "Confirmed".

The Scala side is unchanged: `sbt test`.
