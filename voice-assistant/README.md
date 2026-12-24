# Voice Assistant

A Windows desktop assistant in Turkish. It takes spoken or typed commands: web and YouTube search, time and date, weather, alarms, notes, opening a file from the desktop, sending an email, and shutting down the computer. Shutting down, restarting and emptying the recycle bin ask for confirmation first.

```bash
pip install -r requirements.txt
python SAYN.py
```

Weather and email are optional and read their settings from environment variables:

| Variable | Used for |
|---|---|
| `OPENWEATHER_API_KEY` | Weather |
| `ASSISTANT_EMAIL`, `ASSISTANT_EMAIL_PASSWORD` | Gmail sender and its app password |
| `ASSISTANT_EMAIL_TO` | Email recipient |
