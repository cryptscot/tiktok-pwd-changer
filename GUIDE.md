# TikTok Password Changer - Simple Guide

**Copyright (c) 2024 @sscoott**

⚠️ **LEGAL USE ONLY** - This tool is for educational purposes. Only use on accounts you own or are authorized to access.

---

## 🔧 How It Works

```
User → Telegram Bot → Encrypt Password → TikTok API → Password Changed ✓
```

**Simple Steps:**
1. You send your TikTok sessionid (32-character cookie)
2. You send your new password
3. Bot encrypts your password
4. Bot calls TikTok's official API
5. Your password is changed
6. All data is deleted from memory

---

## 🚀 Quick Setup

### 1. Install Requirements
```bash
pip install telethon requests
```

### 2. Get Your Credentials

**Telegram API:**
- Go to: https://my.telegram.org
- Create app → Copy API ID and API Hash

**Bot Token:**
- Open Telegram → Search `@BotFather`
- Send `/newbot` → Follow steps → Copy token

### 3. Set Environment Variables
```bash
export TELEGRAM_API_ID="your_api_id"
export TELEGRAM_API_HASH="your_api_hash"
export TELEGRAM_BOT_TOKEN="your_bot_token"
```

### 4. Run the Bot
```bash
python tiktok_pwd_changer.py
```

---

## 💬 How to Use

### Step 1: Start Bot
Open Telegram → Find your bot → Send:
```
/start
```

### Step 2: Get Your Sessionid
**In Browser:**
1. Open TikTok and login
2. Press F12 (Developer Tools)
3. Go to: Application → Cookies → tiktok.com
4. Find "sessionid" → Copy the 32-character value

Example: `a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6`

### Step 3: Send Sessionid
Send your sessionid to the bot:
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

### Step 4: Send New Password
Send your new password:
```
MyNewPassword123!
```

### Step 5: Done! ✓
Bot will confirm password changed successfully.

---

## 🔑 Key Features

- ✅ Uses official TikTok API
- ✅ Encrypts password before sending
- ✅ Random device IDs for privacy
- ✅ No data saved anywhere
- ✅ Works in 2-5 seconds
- ✅ Safe and secure

---

## 🐛 Common Issues

**"Invalid sessionid"**
→ Must be exactly 32 characters, letters/numbers only

**"Password too short"**
→ Use at least 6 characters (8+ recommended)

**"Request failed"**
→ Check internet connection, get fresh sessionid

**Bot doesn't respond**
→ Verify bot token is correct and bot is running

---

## 📝 Code Structure

```python
# Main components:
encrypt()                     # Encrypts password with XOR
generate_random_device_id()   # Creates random device ID
get_password_change_params()  # Builds API parameters
get_password_change_headers() # Creates request headers
change_password()             # Handles the API call

# Flow:
/start → Request sessionid → Validate → Request password → Validate → API call → Success/Error
```

---

## ⚠️ Important Notes

- **Never share your sessionid** - It gives full access to your account
- **Only use on your own accounts** - Unauthorized access is illegal
- **Change password if sessionid leaks** - Do it immediately
- **Use strong passwords** - Mix uppercase, lowercase, numbers, symbols
- **All data is temporary** - Nothing is stored after password change

---

## 🤝 Need Help?

1. Check if all requirements are installed
2. Verify environment variables are set
3. Make sure bot token is correct
4. Check Python version (3.7+)
5. Contact @sscoott on Telegram

---

**That's it! Simple and secure password changes.** 🔒

Made with ❤️ by @sscoott | Use responsibly and legally
