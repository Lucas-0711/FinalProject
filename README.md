# Cardiac T1 Mapping: MOLLI, ShMOLLI and SASHA

An interactive extension of the [T1 Mapping chapter](https://qmrlab.org/mooc/t1-mapping)
of the [qMRI mOOC](https://qmrlab.org/mooc/), written as a MyST book. It explains why
measuring T1 in the heart is difficult, how the three most common cardiac methods
(MOLLI, ShMOLLI and SASHA) work, and why they give different results.

**Read it online:** https://lucas-0711.github.io/FinalProject/

Final project for GBM8360E (Polytechnique Montréal), by Lucas Schulze.

## Contents

| Page | Topic | Interactive figures |
|---|---|---|
| 1. Why measure T1 in the heart? | T1 recap, what T1 tells us about the heart, why the heart is hard to measure | a simulated T1 map |
| 2. From inversion recovery to Look-Locker | Look-Locker readouts, T1* and its correction | the magnetization during each readout |
| 3. MOLLI, ShMOLLI and SASHA side by side | how the three methods sample the recovery curve | all three methods side by side |
| 4. What can go wrong | heart rate, newer MOLLI schemes, noise, magnetization transfer, measurements in pig hearts | six figures |
| 5. Summary | key points and a comparison table | none |

Each figure comes with a few "Try this" prompts that say what to change and what to look for.

## About the figures

All figures except one are simulations with a deliberately simplified model (perfect
inversion and saturation pulses, each image treated as one effective pulse, no motion).
They show timing and trends, not exact clinical values. The pig-heart figure shows
measured data from Hafyane et al. (2018).

## Run it locally

You need Python 3. In a terminal, inside this folder (on Windows, use the Anaconda Prompt):

    pip install -r requirements.txt
    myst start --execute

Then open http://localhost:3000. The first build takes about a minute, because all
figure notebooks are executed.

## Repository structure

    01-why-t1-heart.md ... 05-summary.md   the five pages of the book
    index.md                               landing page
    myst.yml                               configuration (table of contents, abbreviations, export)
    bibliography/references.bib            references
    notebooks/                             one notebook per figure
    notebooks/cardiac_sim.py               shared simulation of MOLLI, ShMOLLI and SASHA
    .github/workflows/deploy.yml           builds and publishes the website on every push

## Main sources

- Barral JK, Friedrich MG, Stikov N. Fundamentals of cardiac T1 mapping. In: Yang Q (ed.),
  *T1-Mapping in Myocardial Disease*, Springer, 2018.
- Hafyane T, Karakuzu A, et al., Stikov N. Let's talk about cardiac T1 mapping. *bioRxiv*, 2018.
  doi:10.1101/343079

The full list of references is in `bibliography/references.bib`.

## License

Content licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Built from the GBM8360E MyST book template.
