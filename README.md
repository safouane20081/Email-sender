# 📧 Bulk Email Sender

A lightweight Python automation tool that sends personalized bulk emails
from a CSV file. Instead of sending the same generic email to everyone,
this tool automatically inserts each recipient's name into the message —
making every email feel personal, while saving you hours of manual work.

## ✨ Features
- Reads recipient data from a CSV file (name + email)
- Personalizes each email with the recipient's name
- Sends from your own email address
- Simple configuration — no complex setup required

## 📁 CSV Format
| name        | email                  |
|-------------|------------------------|
| Ahmed Ali   | ahmed@example.com      |
| Sara Hassan | sara@example.com       |

## 🚀 Usage
python email_sender.py --csv contacts.csv --subject "Hello!" --body email.txt
