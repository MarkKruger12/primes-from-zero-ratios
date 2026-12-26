# Primes from zero ratios

[中文版](README.zh-CN.md)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25656415.svg)](https://doi.org/10.5281/zenodo.25656415)

Send only the ratios of the first 300 Riemann zeta zeros, with no units, and a receiver
can recover every prime and prime power up to 31 with a Fourier transform. Run the other
way, primes up to 1,000 give back the first ten zeros.

![Spikes decoded from the zero ratios, compared with random values](spikes.png)

## The idea

It makes sense to me that any advanced alien civilization would possibly communicate
through this medium. Primes and the zeta zeros are the same in anyone's mathematics.
A second is only our unit, so here the message is carried in the ratios.

## What the notebook does

1. Computes the first 300 zeros with `mpmath`.
2. **Sends** only each zero divided by the first one.
3. **Receives** with a tapered cosine sum and peak finding, reading the first spike as 2.
4. Runs a **control**: 300 random values over the same range.
5. Runs the **loom**: the other direction, from primes to zeros, with its own control.
6. Plays the first 12 zeros as tones.

## Result: primes from zeros

Decoded: 2, 3, 4, 5, 7, 8, 9, 11, 13, 16, 17, 19, 23, 25, 27, 29, 31
(29 and 31 come out as 28.99 and 30.99). These are all 17 primes and prime powers up to 31.
The random control does not match.

## The loom: zeros from primes

Euler's product weaves every prime into the zeta function. A tapered sum over the primes up
to 1,000 and their powers, taken from the derivative of the product's logarithm, peaks at
all ten zeros below 50:

| | |
|---|---|
| From primes | 14.13, 21.02, 25.01, 30.42, 32.93, 37.58, 40.92, 43.33, 48.01, 49.77 |
| True zeros | 14.13, 21.02, 25.01, 30.42, 32.94, 37.59, 40.92, 43.33, 48.01, 49.77 |

The same number of random whole numbers gave 20 peaks, none within 0.02 of a zero.

![Zeros recovered from primes, compared with random whole numbers](loom.png)

## Limits

- **The mathematics is not new.** Riemann's explicit formula ties the zeros to the primes
  in both directions, and these spikes are well known (see Mazur and Stein below). This is
  a demonstration, framed as a message without units.
- The receiver has to think of taking a Fourier transform, and has to assume the first
  spike is 2.
- The tapers, peak thresholds and scan windows were chosen by hand, knowing the answers.
- The loom uses a smoothed sum, not the Euler product itself, which does not converge where
  the zeros lie.
- Each direction was run against one random control, with a fixed seed.
- It shows such a message could be decoded. It says nothing about whether anyone is
  sending one.

## Run it

```
pip install -r requirements.txt
jupyter lab zeta_primes.ipynb
```

The first run takes about 40 seconds to compute the zeros. Start the audio at low volume.

## Background

- L. Euler, *Variae observationes circa series infinitas*, 1737: the product over primes.
- B. Riemann, *Über die Anzahl der Primzahlen unter einer gegebenen Grösse*, 1859.
- F. Dyson, "Birds and Frogs", *Notices of the AMS* 56, 2009: if the Riemann hypothesis is
  true, the zeros form a one-dimensional quasicrystal.
- B. Mazur and W. Stein, *Prime Numbers and the Riemann Hypothesis*, Cambridge University
  Press, 2016.
- Prompted by a YouTube Short by @wavexlabs: https://youtube.com/shorts/A-SwRTJj--c

## How it was made

Code and text were written with Claude (Anthropic) at the author's direction.

## Licence

MIT.

Mark David Louise Kruger, Edmonton
