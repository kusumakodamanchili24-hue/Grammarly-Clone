README — Grammar Assistant 
Grammar Assistant is a desktop AI tool built using Python that checks and corrects grammar errors in real time.
It works across text fields like Notepad, Web browsers, or apps like WhatsApp Web, and highlights or corrects mistakes instantly.

 Features
 Real-time grammar & spelling correction
 Works in any text editor or browser
 Online (Gemini API) + Offline (TextBlob) support
 Simple Tkinter interface
 Auto-start background monitoring
 Converts to .exe for sharing easily

Technologies Used
Component | Technology
-----------|-------------
Backend | Python (FastAPI / Flask)
Frontend GUI | Tkinter
Grammar Engine | Google Gemini API + TextBlob
Keyboard Monitor | keyboard, pyautogui, pyperclip
Installer Builder | PyInstaller + Inno Setup
Language | Python 3.11+

Requirements / Dependencies
Flask==3.0.3
requests==2.32.3
textblob==0.19.0
nltk==3.9.2
keyboard==0.13.5
pyautogui==0.9.54
pyperclip==1.9.0
tkintertable==1.3.3
threading
time
os
sys

(Modules like threading, time, os, and sys are built-in Python modules — no need to install.)

Install all dependencies:
pip install -r requirements.txt

 How to Run the Application (Developer Mode)
1. Open terminal in the project directory:
   cd GrammarAssistant_modified/GrammarAssistant
2. Activate virtual environment:
   venv\Scripts\activate
3. Run backend:
   python backend.py
4. Run frontend (main app):
   python launcher.py

Expected Output:
 Gemini connected (online mode).
 Grammar Assistant running — type anywhere!

 Online & Offline Modes
Mode | Description
------|-------------
Online (Gemini) | Uses Gemini API for advanced grammar correction.
Offline (TextBlob) | Works without internet using local NLP correction.

 Convert Python to EXE
pyinstaller --onefile --noconsole launcher.py

 Create Installer (Setup .exe)
1. Install Inno Setup 6.5.4
2. Create a script as below:

[Setup]
AppName=Grammar Assistant
AppVersion=1.0
DefaultDirName={autopf}\GrammarAssistant
OutputDir=dist\installer
OutputBaseFilename=GrammarAssistantSetup

[Files]
Source="dist\launcher.exe"; DestDir="{app}"; Flags: ignoreversion

[Icons]
Name="{autoprograms}\Grammar Assistant"; Filename="{app}\launcher.exe"
Name="{userdesktop}\Grammar Assistant"; Filename="{app}\launcher.exe"

[Run]
Filename="{app}\launcher.exe"; Description="Launch Grammar Assistant"; Flags: nowait postinstall skipifsilent

3. Build → Compile to create GrammarAssistantSetup.exe

 Developer Info
Project: Grammar Assistant
Developer: Saivivek Adigarla
Language: Python
Version: 1.0
Build Tool: PyInstaller + Inno Setup

 License
This software is provided for personal and educational use only.


 Support / Troubleshooting
- Run pip install -r requirements.txt if dependencies are missing.
- Check internet for Gemini API errors.
- Offline mode will automatically use TextBlob.
- Allow installer through antivirus if blocked.