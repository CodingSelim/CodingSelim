# Selim Akl

Economics at METU, Ankara. Working toward quantitative research.

Most of what I do here is checking whether statistics and quant finance libraries give the right answer, against closed forms, high-precision arithmetic or simulation, and fixing them when they don't. I also review other people's fixes the same way, by running them rather than just reading them.

Outside open source I'm CTO at the Global Wine Tourism Organization, where I build and run its web platforms.

## Merged

- **polars**: first value of unbiased `ewm_var` / `ewm_std` is null, not 0
- **statsmodels**: discrete models no longer crash with `full_output=0`
- **linearmodels**: IV F tests leave out the intercept implied by group dummies
- **POT**: label-aware cost correction in domain adaptation was inverted
- **keras**: symmetric padding and `cross` on the torch backend
- **nltk**: ReDoS in the tweet tokenizer, plus three parsing and metric fixes
- **folium**, **mopidy**

## In review

- **arch**: closed-form Student's t moments, the old ones drifted at high orders
- **FinancePy**: monthly rounding of CME conversion factors for ZT, Z3N and ZF
- **vectorbt**: deflated Sharpe ratio with a single trial
- **pytorch-forecasting**: target normalization with `EncoderNormalizer`
- **pyfixest**, **scikit-learn**

I've also reviewed fixes in arch, causalml, EconML, FinancePy, bt, skfolio, spreg, Riskfolio-Lib, statsmodels, cvxpy, QuantLib and gs-quant.

## Competitions

- Kaggle March Machine Learning Mania 2026: 407 / 3,462
- Kaggle Fake or Real, The Impostor Hunt (ESA): 94 / 992
- Economics World Cup 2025: global finalist

## Tools

Python (NumPy, pandas, Polars, SciPy, statsmodels, scikit-learn, LightGBM, XGBoost, PyTorch), SQL / PostgreSQL, TypeScript

[Kaggle](https://kaggle.com/selimakl) · selimakl.inbox@gmail.com
