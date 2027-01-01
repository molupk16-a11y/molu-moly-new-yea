MOLU MOLY — NEW YEAR GREETING WEBSITE

Run on your computer:
1. Install Python 3.
2. Open a terminal in this folder.
3. Run: pip install -r requirements.txt
4. Run: python app.py
5. Open: http://127.0.0.1:5000

Deploy on Render:
1. Upload this project to a GitHub repository.
2. In Render, create a new Web Service and connect that repository.
3. Build command: pip install -r requirements.txt
4. Start command: gunicorn app:app
5. Deploy. Render will provide your public https://...onrender.com link.

Edit the message in templates/index.html. This project uses original canvas fireworks
and floating heart animations; no external image or music files are required.
