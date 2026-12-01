# Student Details App (Streamlit)

Run locally:
    pip install -r requirements.txt
    streamlit run app.py

Deploy on Streamlit Community Cloud:
1. Create a new public GitHub repository and upload app.py, requirements.txt and this README.
2. Go to https://share.streamlit.io and sign in with GitHub.
3. Click "Create app" -> "Deploy a public app from GitHub".
4. Pick your repository, branch "main", main file path "app.py".
5. Click "Deploy". You get a URL like https://<name>.streamlit.app

Note: students.txt is stored on the cloud server's disk, which is reset when the app
restarts or sleeps. For permanent records, use a database or Google Sheets.
