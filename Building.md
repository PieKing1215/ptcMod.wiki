The repo is set up so it should automatically build with the correct toolchain and target (`i686-pc-windows-gnu`).<br>
Feel free to try building on other combinations but idk if it will work.

Steps to build the mod+injector from source:

Clone the repo:
```
git clone https://github.com/PieKing1215/ptcMod.git
```

Build:
```
cargo build --release
```
(there will be a "ptc-mod.exe" and "ptc_mod.dll" in `target/i686-pc-windows-gnu/release/`)

Run:
```
cargo run --release
```