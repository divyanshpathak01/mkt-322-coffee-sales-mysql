# Coffee Sales Dashboard

Deploy on Streamlit Community Cloud with `app.py` as the entry point. Use a private deployment for a live writable database. App users can view and modify records on accessible tables.

Under Advanced settings, add these Streamlit secrets using the connection details for your hosted MySQL database. For local development use `.streamlit/secrets.toml`.

```toml
[mysql]
host = "your-database-host"
port = 3306
database = "coffee_sales_db"
user = "your-app-user"
password = "your-app-password"
```

Import your existing database into the hosted MySQL service before running the app. Analytics use the populated `sales_transactions` table. The table selector manages CRUD for tables available to the configured database user.

Run locally with `pip install -r requirements.txt` followed by `streamlit run app.py`.
