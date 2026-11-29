# cv

Single-page, clean and simple developer CV written with [typst](https://typst.app/), [tailwindcss colors](https://github.com/kaarmu/typst-palettes/blob/main/doc/main.pdf) and published to GitHub Pages.

![cv](https://noxsios.github.io/cv/harry-randazzo-cv.png)

## Building Locally

1. Clone this repo:

```bash
git clone https://github.com/noxsios/cv.git
```

2. cd into the repo:

```bash
cd cv
```

3. Install dependencies ([`typst`](https://github.com/typst/typst), `Source Sans 3` font, and CI check tools) via Homebrew:

```bash
brew bundle install
```

4. Compile the cv:

```bash
make
```

View the `cv.pdf` file in your favorite pdf viewer!

> Checkout the [`typst` docs](https://typst.app/docs/) for help with the `typst` CLI.

## Inspirations

- <https://github.com/BartoszJarocki/cv>
- <https://github.com/sb2nov/resume>

## License

[MIT](https://choosealicense.com/licenses/mit/)
