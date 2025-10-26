cd "c: location"
python -m venv .venv
.venv\Scripts\activate
python -m unittest discover -s Tests -p "login.py"
