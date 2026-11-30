# Lysometry

**Editorial repository for _Lysometry and the Logic of Chebureks_**

The monograph presents the definitions and computational methods of lysometry. It develops tropical and equatorial coordinate functions and examines how integral measurements constrain the reconstruction of prior states. The recovery of Zemlyanka serves as the motivating problem within the model.

## Editions

The original-language manuscript is Russian. Editorial documentation and public correspondence are in English. The [LaTeX transcription](main.tex) preserves the v5 edition’s notation and deliberate illegibilities. Text, equations, and three diagrams are editable; the original cover and Martian formula are included as images. The transcription is not the original typesetting source.

The [v5 release](https://github.com/Slava-Foundation/lysometry/releases/tag/textbook-v5) contains both the reconstructed PDF and the unmodified source PDF. Use the unmodified PDF when exact visual reproduction is required.

The [working edition](https://slava-foundation.github.io/lysometry/) serves the [latest compiled PDF](https://slava-foundation.github.io/lysometry/lysometry.pdf). GitHub Actions checks pull requests and publishes successful builds from `main`.

**Credit, as printed on the source cover:** Кутушкин С. Д., Платонов М. Р., Семёнов М. В., Химиченко Я., and Черн Д. П. The Foundation maintains the transcription; it does not replace the original credits. No general reuse license is asserted for the manuscript or its illustrations.

### Build the textbook

From the repository root, using [Tectonic](https://tectonic-typesetting.github.io/) 0.17.0:

```sh
mkdir -p build
tectonic --untrusted --outdir build main.tex
```

The result is `build/main.pdf`. The first build may download the TeX bundle. The bundled [Noto fonts](fonts/) retain their [SIL Open Font License](fonts/OFL.txt); this license does not apply to the manuscript or figures.

## Contributions

The editors welcome transcription corrections, mathematical counterexamples, and referee reports. Open an [issue](https://github.com/Slava-Foundation/lysometry/issues) or submit a pull request from a fork. See [the editorial instructions](CONTRIBUTING.md) before submitting.

Maintained by the [Slava Foundation](https://github.com/Slava-Foundation).
