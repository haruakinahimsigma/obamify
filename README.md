# Shoukoify

A pixel-rearrangement image transformation app inspired by [Obamify](https://github.com/Spu7Nix/obamify), configured for Shouko Makinohara from *Rascal Does Not Dream*.

Shoukoify keeps the original project's image-matching algorithm: it rearranges pixels from your source image to approximate the target image.

## How to use

1. Launch the app.
2. In the generation setup, select your source image.
3. Select **target** and upload your Shouko image.
4. Adjust the crop so the important features line up.
5. Choose a resolution, proximity importance, and algorithm, then generate.

The target image is selected by the user rather than bundled in this public repository.

## Settings

| Setting | Description |
| --- | --- |
| Resolution | Number of image cells. Higher values preserve more detail but take longer. |
| Proximity importance | Controls how strongly the rearrangement prioritizes matching the target. |
| Algorithm | Genetic is faster; Optimal seeks the mathematically optimal assignment but can be much slower. |

## Run locally

1. Install [Rust](https://www.rust-lang.org/tools/install).
2. For the web build, install the WebAssembly target: `rustup target add wasm32-unknown-unknown`.
3. Install Trunk: `cargo install --locked trunk`.
4. Run: `trunk serve --release --open`.

For a native build, run `cargo run --release`.

## Credits and license

Shoukoify is based on [Obamify](https://github.com/Spu7Nix/obamify) by **Spu7Nix**. The original project's MIT license and copyright notice are retained in this repository. The core transformation algorithm is derived from that project.

The Shouko target image is supplied by the user at runtime and is not bundled with this repository.
