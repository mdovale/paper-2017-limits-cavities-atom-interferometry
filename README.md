# Fundamental limitations of cavity-assisted atom interferometry

M. Dovale-Álvarez, D. D. Brown, A. W. Jones, C. M. Mow-Lowry, H. Miao, A. Freise, 2017.

## Abstract

Atom interferometers employing optical cavities to enhance the beam splitter pulses promise significant advances in science and technology, notably for future gravitational wave detectors. Long cavities, on the scale of hundreds of meters, have been proposed in experiments aiming to observe gravitational waves with frequencies below 1 Hz, where laser interferometers, such as LIGO, have poor sensitivity. Alternatively, short cavities have also been proposed for enhancing the sensitivity of more portable atom interferometers. We explore the fundamental limitations of two-mirror cavities for atomic beam splitting, and establish upper bounds on the temperature of the atomic ensemble as a function of cavity length and three design parameters: the cavity g factor, the bandwidth, and the optical suppression factor of the first and second order spatial modes. A lower bound to the cavity bandwidth is found which avoids elongation of the interaction time and maximizes power enhancement. An upper limit to cavity length is found for symmetric two-mirror cavities, restricting the practicality of long baseline detectors. For shorter cavities, an upper limit on the beam size was derived from the geometrical stability of the cavity. These findings aim to aid the design of current and future cavity-assisted atom interferometers.

## Publication

- Journal: [Physical Review A](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.96.053820)
- DOI: [10.1103/PhysRevA.96.053820](https://doi.org/10.1103/PhysRevA.96.053820)
- arXiv: [1710.02448](https://arxiv.org/abs/1710.02448)

## Build

`make` and `make pdf` build the PDF with pdflatex. The engine and document class are the ones in the source.

`make figures` does not regenerate figures. The figures are the exported PDFs already in the tree. There is no portable figure script.

The references are already in the manuscript, so the build does not run bibtex.

`make clean` removes LaTeX intermediates.

## Citation

```bibtex
@article{dovale2017aifo,
  title = {Fundamental limitations of cavity-assisted atom interferometry},
  author = {M. Dovale-Álvarez, D. D. Brown, A. W. Jones, C. M. Mow-Lowry, H. Miao, A. Freise},
  year = {2017},
  journal = {Physical Review A},
  doi = {10.1103/PhysRevA.96.053820},
  eprint = {1710.02448},
  archiveprefix = {arXiv},
}
```
