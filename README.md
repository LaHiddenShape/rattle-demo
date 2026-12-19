# Rattle: installation and construction of a program

Reference environment: Fedora 44, zsh, ~32 GB of RAM

Prerequisites: x86-64 Linux with AVX2, bash or zsh, `sudo` access.

Keep the name `rattle` for the repository folder. Run each block from the root of that folder, unless stated otherwise.

## 1. Install the tools

1. Install the required packages: `sudo apt install build-essential curl gawk git` on Debian or Ubuntu, `sudo dnf install gcc curl diffutils git` on Fedora.
2. Clone the repository in the working folder:

```sh
git clone https://github.com/anthropics/rattle.git
cd rattle
```

3. Install rustup, Bazelisk and the versions that Rattle requires:

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal
. ~/.cargo/env
sudo curl -fsSLo /usr/local/bin/bazel https://github.com/bazelbuild/bazelisk/releases/latest/download/bazelisk-linux-amd64
sudo chmod +x /usr/local/bin/bazel
(cd antt && rustup install && rustup target add x86_64-unknown-linux-musl && cargo --version)
(cd rattle && bazel --version)
```

4. Verify that `cargo 1.99.0-nightly` and `bazel 9.3.1` are displayed.
5. If the distribution already provides Rust, ignore the message `cannot install while Rust is installed`. To keep that version in other projects, run `rustup toolchain link system /usr && rustup default system`.

## 2. Build the compiler

One-time operation. Allow 4 to 6 hours on 12 cores.

1. Restart the machine. Open only a terminal and change to the root of the repository.
2. Run `free -g` and verify that the last column (`available`) reads at least **24**. Otherwise, identify the processes responsible with `ps aux --sort=-rss | head`, then stop them.
3. Start the build:

```sh
systemd-run --user --collect --unit=rattle-bootstrap \
  --working-directory="$PWD/rattle" --setenv=PATH="$PATH" \
  -p Type=exec -p OOMPolicy=continue -p ManagedOOMPreference=avoid \
  -p StandardOutput=truncate:"$HOME/rattle.log" \
  systemd-inhibit --what=sleep ./bootstrap.sh
tail -F ~/rattle.log
```

4. Without systemd, disable sleep, run `(cd rattle && ./bootstrap.sh)` and keep the terminal open.
5. Do not log out and do not restart before the end. With systemd, closing the terminal has no effect.
6. Do not interrupt the build when it is silent, even for an hour. Check its state with `systemctl --user status rattle-bootstrap`.
7. Wait for the message `Stages 4 and 5 are equal`. Leave the log with `Ctrl+C`, then run:

```sh
cp rattle/build/rattle ~/rattle-backup
(cd rattle && echo hello | bazel run //tests/programs/cat)
```

8. Verify that `hello` is displayed. Allow about 5 minutes for this first run.

## 3. Build a program

Example: `wordfreq FILE` displays the most frequent words of a file. `src/main.rs` contains the program, in ordinary Rust. `src/bar.rt` contains the rule to prove: a bar never exceeds its maximum width.

1. Create the project beside the repository:

```sh
mkdir -p ../wordfreq/{src,proofs}
cd ../wordfreq
cp ../rattle/rattle/.bazelversion .

cat > MODULE.bazel <<'EOF'
bazel_dep(name = "rattle")
local_path_override(module_name = "rattle", path = "../rattle/rattle")
EOF

cat > BUILD.bazel <<'EOF'
load("@rattle//bazel:rules.bzl", "rattle_binary")

rattle_binary(
    name = "wordfreq",
    deps = ["@rattle//library/std"],
)
EOF

cat > src/main.rs <<'EOF'
mod bar;

use std::collections::HashMap;
use std::process::ExitCode;
use std::{env, fs, io};

fn main() -> io::Result<ExitCode> {
    let Some(path) = env::args().nth(1) else {
        eprintln!("usage: wordfreq FILE");
        return Ok(ExitCode::FAILURE);
    };
    let text = fs::read_to_string(path)?;

    let mut counts: HashMap<String, usize> = HashMap::new();
    for word in text.split_whitespace() {
        *counts.entry(word.to_lowercase()).or_insert(0) += 1;
    }

    let mut ranked: Vec<(String, usize)> = counts.into_iter().collect();
    ranked.sort_by(|a, b| b.1.cmp(&a.1).then_with(|| a.0.cmp(&b.0)));
    for (word, count) in ranked.iter().take(10) {
        println!("{count:>5} {word:<12} {}", "#".repeat(bar::at_most(*count, 40)));
    }
    Ok(ExitCode::SUCCESS)
}
EOF

cat > src/bar.rt <<'EOF'
pub fn at_most(value: usize, limit: usize) -> usize
    ensures { result ≤ limit }
{
    if value < limit { value } else { limit }
}
EOF

cat > proofs/Lib.antt <<'EOF'
pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic
EOF
```

2. Prove, compile and run from the `wordfreq` folder. Allow about 5 minutes the first time:

```sh
bazel build :wordfreq && ./bazel-bin/wordfreq ../rattle/README.md
```

3. Check the proof. In `src/bar.rt`, replace `{ limit }` with `{ value }`, run the command again and observe the failure. Then restore `{ limit }`.

## 4. Develop a project

Run the commands of this step from the project folder.

1. Write the program in ordinary Rust in `src/`.
2. Place the critical logic in a `.rt` file. Declare its guarantees with `ensures`.
3. While writing, list the missing proofs with `bazel run :wordfreq.dev`.
4. To release, add `o3 = True,` to the rule in `BUILD.bazel`, build again, then distribute `bazel-bin/wordfreq`.
5. To delegate the code and the proofs to Claude, run:

```sh
mkdir -p .claude && cp -r ../rattle/skills .claude/
claude --add-dir ../rattle
```

## 5. Observe the limits

- Use only the Rattle standard library (files, network, threads) and the code of the project. Do not plan for crates.io dependencies.
- Do not plan to start other processes. The library does not allow it.
- Do not deploy to production. Rattle is an unaudited research preview.

## 6. Maintain the installation

- **Update:** run `git pull`, then repeat step 2, replacing `./bootstrap.sh` with `./bootstrap.sh build/rattle`. Allow about 45 minutes. Never omit the argument: without it, the script first deletes the compiler.
- **Restore the compiler:** run `cp ~/rattle-backup rattle/build/rattle`.
- **Resume after a stop at stage 2 or later:** run `cp rattle/build/stage1/bootstrap ~/rattle-stage1`, then repeat step 2, replacing `./bootstrap.sh` with `./bootstrap.sh ~/rattle-stage1`. Untested procedure.

## Validation status (December 19, 2026)

- **Verified:** step 1 and the creation of the project, in Fedora 44, Debian 12 and Ubuntu 26.04 containers; the first phase of step 2, on Fedora 44.
- **Not verified:** the rest of the build, the compilation of the example by Rattle and the associated proof.
