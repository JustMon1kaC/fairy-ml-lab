# FAIRY ML Lab

**Research question** · How well can a model forecast short-term volatility when it sees only the information available at the forecast cutoff?

This workspace is for small, reproducible time-series experiments. The first planned example compares a simple baseline with a learned forecast on a synthetic sequence. A reader should be able to regenerate the inputs, move the cutoff and inspect how errors change across time.

## How to read a result

| Item | What the experiment should report |
| --- | --- |
| Target | Exact forecast horizon, observability time and units |
| Data | Generator, seed and the date range of each split |
| Baseline | A simple forecast evaluated on the same observations |
| Evaluation | Absolute errors by period, uncertainty and limitations |
| Reproduction | Environment, test command and expected output |

Forecast accuracy and portfolio returns answer different questions. Each example should state exactly which quantity it measures.

## Current status

Repository setup is complete. The first runnable example is pending. The [checks](https://github.com/JustMon1kaC/fairy-ml-lab/actions) verify file exclusions and Python syntax. No trained models, performance numbers or raw datasets are published here.
