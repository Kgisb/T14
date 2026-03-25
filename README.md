# AOP Streamlit App (v14)

Fixes:
- Resolved another KeyError in Program Fee Analysis caused by sorting on `AOP_GSV`
- Added robust handling for either `AOP GSV` or `AOP_GSV`
- Falls back to sorting by fee only when GSV column is unavailable

## Run
```bash
pip install -r requirements.txt
streamlit run app.py
```
