unzip bugbounty-agent.zip && cd bugbounty-agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium

python main.py check_apis
python main.py interactive

