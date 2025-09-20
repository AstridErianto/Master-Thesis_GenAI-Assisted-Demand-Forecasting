# Master-Thesis_GenAI-Assisted-Demand-Forecasting
## How to run
1) (Optional) Create env: `pip install -r requirements.txt`
2) Fetch data: `python data/fetch_data.py`  # if raw files aren’t present
3) Choose an experiment:
   - C1: experiments/combo1/config.yaml  (short history / minimal drivers)
   - C2: experiments/combo2/config.yaml  (add calendar features)
   - C3: experiments/combo3/config.yaml  (add price/promo + calendar)
4) Open the notebooks in that folder and run in order: 10 → 20 → 30 → 40
5) Metrics and forecasts are saved under `results/<combo>/`.
Prompts used are logged in `/prompts/<combo>_prompts.json`.
