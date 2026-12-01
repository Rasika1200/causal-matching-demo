# Does job training raise earnings? Propensity score matching on the LaLonde data

> One-line summary of your result goes here once you have it.

## The question

<!-- 2-3 sentences: what the NSW job-training program was, and why you can't
just compare the earnings of trainees and non-trainees. -->

## Why a naive comparison fails

<!-- Your naive estimate, and which variables were badly imbalanced between
groups (cite your standardized mean differences). -->

## Method

<!-- Propensity score model, matching approach (nearest neighbor, caliper,
with/without replacement), and why you chose them. -->

## Results

| Estimate | Effect on 1978 earnings |
|---|---|
| Experimental benchmark (randomized) | |
| Naive observational comparison | |
| Propensity score matching (ATT) | |

<!-- Add your balance plot: notebooks/... or an images/ folder. -->

## Assumptions and limitations

<!-- No unmeasured confounding, overlap, SUTVA: which are plausible here,
and what could still bias the result. -->

## How this applies in banking

<!-- One paragraph: e.g. measuring the effect of a card offer or a fraud alert
when the bank chose who received it. -->

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/causal_matching.ipynb
```

## Data

LaLonde (1986) / Dehejia & Wahba (1999) NSW treated sample with CPS
comparison group, via the `causaldata` package (Cunningham, *Causal
Inference: The Mixtape*).
