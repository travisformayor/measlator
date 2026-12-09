# Measlator

Measlator simulates a measles outbreak in a K-8 school and shows what happens when the school restricts contact between grades or between classes.

**Live app:** https://measlator.streamlit.app/

![The Measlator app: the contact matrix of a school with contact restricted between classes, and three scenarios compared after a run](docs/screenshot.png)

## What it does

- Builds a K-8 school from a class size and a number of classes per grade.
- Shows the school's contact matrix as a heatmap.
- Applies a restriction between grades or between classes, and shows the new reproduction number.
- Runs many random outbreaks from one first case, plots them, and gives the chance of an outbreak (3 or more cases).
- Compares scenarios side by side, and saves each plot as a PNG.

## Run it

The hosted app needs no setup. To run it on your own machine you need Python 3.10 or later.

With [uv](https://docs.astral.sh/uv/):

```bash
uv run streamlit run app.py
```

With pip:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```

The same model also runs as a script, without the app: `uv run python run_simulator.py` simulates the three presets and draws their plots.

## How it works

The model starts from the [epiENGAGE Measles Outbreak Simulator](https://epiengage-measles.tacc.utexas.edu/) of the University of Texas at Austin [1], a stochastic SEIR model with vaccination for the students of one school. Measlator keeps its structure, its random stepping, and its values for $R_0$ (15), the latent period (10.5 days), and vaccine efficacy (0.997). It changes these parts:

| | epiENGAGE [1] | Measlator |
|---|---|---|
| Groups | One evenly mixed school | One group per class, joined by a contact matrix |
| Intervention | None | Contact restricted between grades or classes, at strength $r$ |
| Vaccine | Leaky | All-or-nothing: a share $VE$ of vaccinated students is fully protected |
| Transmission | $\beta$ from $R_0$ | A chance $p$ per contact, solved from $R_0$ on the unrestricted matrix |
| Outbreak | 10 or more new infections | 3 or more related cases, the CDC definition [4] |

### The contact matrix

$c_{mn}$ is the number of contacts per day that one student in class $m$ has with the students of class $n$. The force of infection on class $m$ is

$$\lambda_m = p \sum_n c_{mn}\,\frac{I_n}{N_n},$$

where $N_n$ is the size of class $n$, $I_n$ is how many of its students are infectious, and $p$ is the chance that one contact with an infectious student passes measles on [5].

Every student has $c$ contacts a day on average, and four shares say where they go. The shares add to 1.

| Share of a student's contacts | Default | Source |
|---|---|---|
| Own class | 0.76 | Measured in a primary school [2] |
| Other classes in the grade, together | 0.11 | Measured in a primary school [2] |
| Grades one apart, together | 0.0752 | Mixing ratios by grade distance [3], converted to a share for a nine-grade school |
| Grades two or more apart, together | 0.0548 | The remainder |

### Restriction

A restriction multiplies each contact it covers by $1 - r$:

- **Between grades:** every contact between two classes in different grades.
- **Between classes:** every contact between two different classes. This includes the restriction between grades.

Restricted contacts are removed, not moved somewhere else, so a student's total contacts fall. The presets use $r = 0.8$.

### Reproduction numbers

$R_0$ is the largest eigenvalue of the next-generation matrix of the unrestricted school [5]:

$$(G_0)_{mn} = \frac{N_m}{N_n}\,\frac{p\,c_{mn}}{\gamma},$$

where $1/\gamma$ is the infectious period. $p$ is solved once so that this eigenvalue equals $R_0$. Then $p$ stays fixed. The same eigenvalue, from the restricted matrix and with the susceptible students $S_m(0)$ in place of $N_m$, is the effective reproduction number $R_e$.

## Sources

1. Texas Advanced Computing Center (2025). *epiENGAGE Measles Outbreak Simulator*. https://epiengage-measles.tacc.utexas.edu/
2. Stehle, J., Voirin, N., Barrat, A., et al. (2011). High-Resolution Measurements of Face-to-Face Contact Patterns in a Primary School. *PLoS ONE* 6(8): e23176. https://doi.org/10.1371/journal.pone.0023176
3. Grantz, K. H., Cummings, D. A. T., Zimmer, S., et al. (2021). Age-specific social mixing of school-aged children in a US setting using proximity detecting sensors and contact surveys. *Scientific Reports* 11: 2319. https://doi.org/10.1038/s41598-021-81673-y
4. CDC (2026). *Measles Cases and Outbreaks*. https://www.cdc.gov/measles/data-research/index.html
5. Larremore, D. (2026). *Lecture 6: Population Structure and Contacts*. CSCI 4897/5897, University of Colorado Boulder.

## Cite

Strand, E., Selman, L., and Uhrig, T. (2026). *Measlator: a stochastic measles simulator for contact restriction in K-8 schools*. https://github.com/travisformayor/measlator

## License

MIT. See [LICENSE](LICENSE).
