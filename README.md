# 📧 Bulk Email Sender

> Automate personalized email campaigns with a single Python script.

## 📌 Overview

Bulk Email Sender is a Python automation tool that reads a list of
recipients from a CSV file and sends each person a personalized email
with their name dynamically inserted into the message body.
Perfect for newsletters, announcements, invitations, or any
use case where you need to reach many people individually.

## ✨ Features

- 📂 Reads contacts from a simple CSV file
- 🧑 Personalizes each email with the recipient's first name
- 📤 Sends from your own Gmail or SMTP email account
- ⚡ Fast and lightweight — no external dependencies
- 🔒 Secure — credentials handled via environment variables

## 🛠️ Requirements

- Python 3.8+
- A Gmail account (or any SMTP server)

## ⚙️ Installation

git clone https://github.com/yourusername/bulk-email-sender
cd bulk-email-sender
pip install -r requirements.txt

## 📁 CSV Format

Prepare your contacts.csv file like this:

name,email
Ahmed Ali,ahmed@example.com
Sara Hassan,sara@example.com
Youssef Rami,youssef@example.com

## 🔧 Configuration

Create a .env file with your credentials:

SENDER_NAME=Your Name
SENDER_EMAIL=your@gmail.com
SENDER_PASSWORD=your_app_password

## 🚀 Usage

python email_sender.py \
  --csv contacts.csv \
  --subject "Important Announcement" \
  --body message.txt

## 📬 How It Works

1. The program reads each row from the CSV file
2. It replaces {name} in your email template with the recipient's name
3. It sends the personalized email via SMTP
4. It logs the result for each recipient

## 📄 License
MIT License — free to use and modify.
