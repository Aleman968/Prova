
MG ANALISI APP – FILES

Contenuto:
- football_mg_auto_app_gsheet_log.py  (APP PRINCIPALE)

Avvio locale:
python -m streamlit run football_mg_auto_app_gsheet_log.py

Requisiti minimi:
streamlit
pandas
numpy
gspread
google-auth

Configurazione Google Sheet (Streamlit Secrets):
[gsheets]
spreadsheet_id = "..."
worksheet_name = "MG STORICO"
creds_json = {SERVICE_ACCOUNT_JSON}
