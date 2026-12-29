# Tandrima Nandy - Portfolio (Flask + SQLite)

## Run in VS Code
1. Open this folder in VS Code (File > Open Folder).
2. Open a terminal (Ctrl + `) and run:
   python -m venv venv
   venv\Scripts\activate          (Windows)   |   source venv/bin/activate   (Mac/Linux)
   pip install -r requirements.txt
   python app.py
3. Open http://127.0.0.1:5000

## Add your images
- static/images/profile.jpg            -> your portrait (shows "TN" until added)
- static/images/data-sense-ai.png      -> Data Sense AI screenshot
- static/images/symptom-sense-ai.png   -> Symptom Sense AI screenshot
- static/images/n8n-agentic-ai/        -> N8N Agentic AI screenshots (numbered file names set the order and captions)

## Notes
- portfolio.db is created automatically on first run (projects, skills, timeline, certificates, messages).
- Contact messages are saved in SQLite. Admin access is disabled until you set
  `ADMIN_KEY` (PowerShell: `$env:ADMIN_KEY = 'your-private-key'`). Then view
  `/admin/messages?key=your-private-key`.
- Debug mode is off by default. For local development only, set `$env:FLASK_DEBUG = '1'`.
- Zoom the universe with the +/- buttons or Ctrl + mouse wheel; drag empty space to pan.
- Back up portfolio.db before changing stored content; deleting it also deletes contact messages.
- To refresh certificates from the lists in app.py, run `python refresh_certs.py`.
- Run regression checks with `python -m unittest discover -s tests -v`.
- The N8N Agentic AI section text lives in AI_CONCEPTS and AI_FLOWS in app.py.
