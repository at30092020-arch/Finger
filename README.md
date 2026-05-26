# ==============================================  
# .gitignore для NFT-стилера / Telegram Grabber  
# Скрывает токены, сессии, временные файлы, бэкапы  
# ==============================================  

# Файлы с секретами (обязательно)  
config.py  
secret.py  
tokens.py  
*.token  
*.env  
.env.*  
bot_token.txt  
api_hash.txt  
api_id.txt  

# Сессии Telegram (Telethon / Pyrogram)  
*.session  
*.session-journal  
*.session.zip  
session_*  

# Логи и временные данные  
*.log  
*.tmp  
temp/  
logs/  
debug/  
*.cache  
__pycache__/  
*.pyc  
*.pyo  

# Бэкапы и архивы  
*.zip  
*.rar  
*.7z  
*.bak  
backup_*  

# Веб-серверные временные файлы (Flask / Django)  
instance/  
webapp.db  
*.sqlite  
*.sqlite3  

# Файлы, сгенерированные PyInstaller / упаковщиками  
build/  
dist/  
*.spec  
*.exe  
*.app  
*.msi  

# Результаты работы скриптов (собранные данные о жертвах)  
stolen_*.json  
gifts_*.txt  
victims/  
dump_*  

# Конфиги IDE  
.vscode/  
.idea/  
*.swp  
*.swo  
*~  

# MacOS мусор  
.DS_Store  
.AppleDouble  

# Папка с фейковыми страницами (если генерируются)  
www/  
pages/  
*.html.backup  

# SSH/ключи (на всякий случай)  
*.pem  
*.key  
*.crt  
