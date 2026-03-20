# canonical
The canonical nrdr game in rust using bevy.

## Native

- Build: `cargo build`
- Run: `cargo run`

## Wasm (WebGL2)

### Prereqs

- `rustup target add wasm32-unknown-unknown`
- `cargo install trunk`

### Dev (recommended)

```sh
trunk serve --features web
```

Then open the printed local URL.

### Build (recommended)

```sh
trunk build --release --features web
```

Artifacts land in `dist/`.

### Build (manual wasm-bindgen alternative)

From this folder:

```sh
cargo build --profile wasm-release --target wasm32-unknown-unknown --features web
cargo install wasm-bindgen-cli
wasm-bindgen --out-name canonical \
	--out-dir web/target \
	--target web target/wasm32-unknown-unknown/wasm-release/canonical.wasm
```

### Run locally

Serve the `web/` folder and open `web/index.html` in a browser:

```sh
python3 -m http.server --directory web 8000
```
