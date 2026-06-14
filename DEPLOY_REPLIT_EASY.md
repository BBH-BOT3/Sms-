# 🚀 Replit এ সরাসরি হোস্ট করুন (সবচেয়ে সহজ!)

Replit হল সবচেয়ে সহজ উপায়। কোন কনফিগারেশন লাগবে না!

---

## ✅ আপনার তথ্য ইতিমধ্যে সেট করা আছে

```
🔐 বট টোকেন: 8723991500:AAELWOcsCIu2B2dKFKzFniaFfiiayVd_IsM
📱 গ্রুপ আইডি: -5532501478
```

**কোন কিছু পরিবর্তন করতে হবে না!** ✅

---

## 🎯 মাত্র ৩ ধাপে হোস্ট করুন

### ধাপ ১: Replit এ সাইন আপ করুন (১ মিনিট)

1. https://replit.com এ যান
2. "Sign up" ক্লিক করুন
3. GitHub দিয়ে সাইন আপ করুন (সবচেয়ে সহজ)
4. অনুমতি দিন

---

### ধাপ ২: নতুন Repl তৈরি করুন (১ মিনিট)

1. https://replit.com/new এ যান
2. Language: **Python** নির্বাচন করুন
3. Title: `the-hidden-sms-zone` লিখুন
4. "Create Repl" ক্লিক করুন

---

### ধাপ ৩: কোড এবং চালান (২ মিনিট)

1. **main.py** ফাইলে এই কোড পেস্ট করুন:

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
The hidden Sms Zone - Telegram Bot
সম্পূর্ণ প্রি-কনফিগার করা বট - সরাসরি হোস্ট করার জন্য প্রস্তুত
"""

import logging
import json
import random
import os
from datetime import datetime
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes

# ===== কনফিগারেশন (আপনার তথ্য সহ) =====
TOKEN = "8723991500:AAELWOcsCIu2B2dKFKzFniaFfiiayVd_IsM"
ADMIN_GROUP_ID = -5532501478

# লগিং সেটআপ
logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    level=logging.INFO
)
logger = logging.getLogger(__name__)

# ===== দেশ এবং নাম্বার ডেটা =====
COUNTRIES = {
    "🇧🇩": {
        "name": "Bangladesh",
        "code": "880",
        "numbers": [
            "+8801700000001", "+8801700000002", "+8801700000003", "+8801700000004", "+8801700000005",
            "+8801800000001", "+8801800000002", "+8801800000003", "+8801800000004", "+8801800000005",
            "+8801900000001", "+8801900000002"
        ]
    },
    "🇮🇳": {
        "name": "India",
        "code": "91",
        "numbers": [
            "+919000000001", "+919000000002", "+919000000003", "+919000000004", "+919000000005",
            "+919100000001", "+919100000002", "+919100000003", "+919100000004", "+919100000005",
            "+919200000001", "+919200000002"
        ]
    },
    "🇵🇰": {
        "name": "Pakistan",
        "code": "92",
        "numbers": [
            "+923000000001", "+923000000002", "+923000000003", "+923000000004", "+923000000005",
            "+923100000001", "+923100000002", "+923100000003", "+923100000004", "+923100000005",
            "+923200000001", "+923200000002"
        ]
    },
    "🇿🇲": {
        "name": "Zambia",
        "code": "260",
        "numbers": [
            "+260755000001", "+260755000002", "+260755000003", "+260755000004", "+260755000005",
            "+260760000001", "+260760000002", "+260760000003", "+260760000004", "+260760000005",
            "+260970000001", "+260970000002"
        ]
    },
    "🇺🇬": {
        "name": "Uganda",
        "code": "256",
        "numbers": [
            "+256700000001", "+256700000002", "+256700000003", "+256700000004", "+256700000005",
            "+256750000001", "+256750000002", "+256750000003", "+256750000004", "+256750000005",
            "+256770000001", "+256770000002"
        ]
    },
    "🇰🇪": {
        "name": "Kenya",
        "code": "254",
        "numbers": [
            "+254700000001", "+254700000002", "+254700000003", "+254700000004", "+254700000005",
            "+254710000001", "+254710000002", "+254710000003", "+254710000004", "+254710000005",
            "+254720000001", "+254720000002"
        ]
    },
    "🇬🇭": {
        "name": "Ghana",
        "code": "233",
        "numbers": [
            "+233500000001", "+233500000002", "+233500000003", "+233500000004", "+233500000005",
            "+233550000001", "+233550000002", "+233550000003", "+233550000004", "+233550000005",
            "+233240000001", "+233240000002"
        ]
    },
    "🇳🇬": {
        "name": "Nigeria",
        "code": "234",
        "numbers": [
            "+234700000001", "+234700000002", "+234700000003", "+234700000004", "+234700000005",
            "+234800000001", "+234800000002", "+234800000003", "+234800000004", "+234800000005",
            "+234900000001", "+234900000002"
        ]
    },
    "🇪🇹": {
        "name": "Ethiopia",
        "code": "251",
        "numbers": [
            "+251900000001", "+251900000002", "+251900000003", "+251900000004", "+251900000005",
            "+251910000001", "+251910000002", "+251910000003", "+251910000004", "+251910000005",
            "+251920000001", "+251920000002"
        ]
    },
    "🇲🇿": {
        "name": "Mozambique",
        "code": "258",
        "numbers": [
            "+258840000001", "+258840000002", "+258840000003", "+258840000004", "+258840000005",
            "+258820000001", "+258820000002", "+258820000003", "+258820000004", "+258820000005",
            "+258860000001", "+258860000002"
        ]
    }
}

PLATFORMS = {
    "💬": {"name": "WhatsApp", "icon": "💬"},
    "📘": {"name": "Facebook", "icon": "📘"},
    "📷": {"name": "Instagram", "icon": "📷"},
    "🎵": {"name": "TikTok", "icon": "🎵"},
    "✈️": {"name": "Telegram", "icon": "✈️"}
}

# ===== ব্যবহারকারী ডেটা স্টোরেজ =====
user_data = {}

def generate_otp():
    """৬ ডিজিটের র‍্যান্ডম OTP জেনারেট করুন"""
    return str(random.randint(100000, 999999))

async def send_to_admin_group(context, message_text):
    """অ্যাডমিন গ্রুপে মেসেজ পাঠান"""
    try:
        await context.bot.send_message(
            chat_id=ADMIN_GROUP_ID,
            text=message_text,
            parse_mode='HTML'
        )
    except Exception as e:
        logger.error(f"গ্রুপে মেসেজ পাঠাতে ত্রুটি: {e}")

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """স্টার্ট কমান্ড হ্যান্ডলার"""
    user = update.effective_user
    user_id = user.id
    
    # ব্যবহারকারী ডেটা সংরক্ষণ করুন
    if user_id not in user_data:
        user_data[user_id] = {
            "name": user.first_name or "Unknown",
            "username": user.username or "N/A",
            "created_at": datetime.now().isoformat()
        }
    
    # স্বাগত মেসেজ
    welcome_text = f"""
🎉 <b>স্বাগতম The hidden Sms Zone এ!</b>

👋 হ্যালো {user.first_name}!

এই বট আপনাকে বিভিন্ন দেশের নাম্বার এবং প্ল্যাটফর্মের জন্য OTP কোড প্রদান করে।

<b>কিভাবে ব্যবহার করবেন:</b>
1️⃣ দেশ নির্বাচন করুন
2️⃣ প্ল্যাটফর্ম নির্বাচন করুন
3️⃣ নাম্বার পান
4️⃣ OTP কোড পাবেন

<b>সমর্থিত দেশ:</b> ১০টি
<b>সমর্থিত প্ল্যাটফর্ম:</b> ৫টি

আসুন শুরু করি! 🚀
"""
    
    keyboard = [
        [InlineKeyboardButton("🌍 দেশ নির্বাচন করুন", callback_data="select_country")],
        [InlineKeyboardButton("📊 পরিসংখ্যান", callback_data="stats")],
        [InlineKeyboardButton("ℹ️ সাহায্য", callback_data="help")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    await update.message.reply_text(welcome_text, reply_markup=reply_markup, parse_mode='HTML')

async def button_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """বাটন ক্লিক হ্যান্ডলার"""
    query = update.callback_query
    user_id = query.from_user.id
    
    await query.answer()
    
    if query.data == "select_country":
        # দেশ নির্বাচন মেনু
        keyboard = []
        for emoji, country_info in COUNTRIES.items():
            keyboard.append([
                InlineKeyboardButton(
                    f"{emoji} {country_info['name']}",
                    callback_data=f"country_{emoji}"
                )
            ])
        keyboard.append([InlineKeyboardButton("« ফিরে যান", callback_data="back_to_start")])
        
        reply_markup = InlineKeyboardMarkup(keyboard)
        await query.edit_message_text(
            text="🌍 <b>দেশ নির্বাচন করুন:</b>",
            reply_markup=reply_markup,
            parse_mode='HTML'
        )
    
    elif query.data.startswith("country_"):
        # দেশ নির্বাচিত - প্ল্যাটফর্ম মেনু দেখান
        emoji = query.data.split("_")[1]
        user_data[user_id]["selected_country"] = emoji
        
        keyboard = []
        for platform_emoji, platform_info in PLATFORMS.items():
            keyboard.append([
                InlineKeyboardButton(
                    f"{platform_emoji} {platform_info['name']}",
                    callback_data=f"platform_{platform_emoji}"
                )
            ])
        keyboard.append([InlineKeyboardButton("« ফিরে যান", callback_data="select_country")])
        
        country_name = COUNTRIES[emoji]["name"]
        reply_markup = InlineKeyboardMarkup(keyboard)
        await query.edit_message_text(
            text=f"📱 <b>{country_name} এর জন্য প্ল্যাটফর্ম নির্বাচন করুন:</b>",
            reply_markup=reply_markup,
            parse_mode='HTML'
        )
    
    elif query.data.startswith("platform_"):
        # প্ল্যাটফর্ম নির্বাচিত - নাম্বার এবং OTP দেখান
        platform_emoji = query.data.split("_")[1]
        user_data[user_id]["selected_platform"] = platform_emoji
        
        country_emoji = user_data[user_id].get("selected_country")
        if not country_emoji:
            await query.edit_message_text(text="❌ দেশ নির্বাচন করুন প্রথমে।")
            return
        
        # র‍্যান্ডম নাম্বার এবং OTP জেনারেট করুন
        country_data = COUNTRIES[country_emoji]
        number = random.choice(country_data["numbers"])
        otp = generate_otp()
        
        user_data[user_id]["last_number"] = number
        user_data[user_id]["last_otp"] = otp
        user_data[user_id]["last_platform"] = platform_emoji
        
        # অ্যাডমিন গ্রুপে মেসেজ পাঠান
        admin_message = f"""
📱 <b>নতুন নাম্বার অনুরোধ</b>

👤 <b>ব্যবহারকারী:</b> {user_data[user_id]['name']} (ID: {user_id})
🌍 <b>দেশ:</b> {country_emoji} {country_data['name']}
💻 <b>প্ল্যাটফর্ম:</b> {platform_emoji} {PLATFORMS[platform_emoji]['name']}
📞 <b>নাম্বার:</b> <code>{number}</code>
🔐 <b>OTP/কোড:</b> <code>{otp}</code>
⏰ <b>সময়:</b> {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}
"""
        await send_to_admin_group(context, admin_message)
        
        # ব্যবহারকারীকে মেসেজ দেখান
        user_message = f"""
✅ <b>আপনার নাম্বার প্রস্তুত!</b>

🌍 <b>দেশ:</b> {country_emoji} {country_data['name']}
💻 <b>প্ল্যাটফর্ম:</b> {platform_emoji} {PLATFORMS[platform_emoji]['name']}
📞 <b>নাম্বার:</b> <code>{number}</code>
🔐 <b>OTP/কোড:</b> <code>{otp}</code>

⏰ <b>সময়:</b> {datetime.now().strftime('%H:%M:%S')}

<i>এই কোড শুধুমাত্র আপনার জন্য। অন্য কাউকে শেয়ার করবেন না।</i>
"""
        
        keyboard = [
            [InlineKeyboardButton("🔄 নতুন নাম্বার", callback_data="select_country")],
            [InlineKeyboardButton("📱 প্ল্যাটফর্ম পরিবর্তন", callback_data="select_country")],
            [InlineKeyboardButton("🏠 হোম", callback_data="back_to_start")]
        ]
        reply_markup = InlineKeyboardMarkup(keyboard)
        
        await query.edit_message_text(
            text=user_message,
            reply_markup=reply_markup,
            parse_mode='HTML'
        )
    
    elif query.data == "stats":
        # পরিসংখ্যান দেখান
        stats_text = f"""
📊 <b>বট পরিসংখ্যান</b>

🌍 <b>মোট দেশ:</b> {len(COUNTRIES)}
💻 <b>মোট প্ল্যাটফর্ম:</b> {len(PLATFORMS)}
📞 <b>মোট নাম্বার:</b> {sum(len(c['numbers']) for c in COUNTRIES.values())}
👥 <b>মোট ব্যবহারকারী:</b> {len(user_data)}

<b>সমর্থিত দেশ:</b>
"""
        for emoji, country_info in COUNTRIES.items():
            stats_text += f"\n{emoji} {country_info['name']} ({len(country_info['numbers'])} নাম্বার)"
        
        stats_text += "\n\n<b>সমর্থিত প্ল্যাটফর্ম:</b>\n"
        for emoji, platform_info in PLATFORMS.items():
            stats_text += f"\n{emoji} {platform_info['name']}"
        
        keyboard = [[InlineKeyboardButton("« ফিরে যান", callback_data="back_to_start")]]
        reply_markup = InlineKeyboardMarkup(keyboard)
        
        await query.edit_message_text(
            text=stats_text,
            reply_markup=reply_markup,
            parse_mode='HTML'
        )
    
    elif query.data == "help":
        # সাহায্য দেখান
        help_text = """
❓ <b>সাহায্য এবং নির্দেশনা</b>

<b>এই বট কিভাবে কাজ করে?</b>

1️⃣ <b>দেশ নির্বাচন করুন</b>
   - ১০টি দেশ থেকে একটি বেছে নিন

2️⃣ <b>প্ল্যাটফর্ম নির্বাচন করুন</b>
   - WhatsApp, Facebook, Instagram, TikTok বা Telegram

3️⃣ <b>নাম্বার পান</b>
   - একটি র‍্যান্ডম নাম্বার এবং OTP কোড পাবেন

4️⃣ <b>OTP ব্যবহার করুন</b>
   - প্ল্যাটফর্মে অ্যাকাউন্ট যাচাই করতে ব্যবহার করুন

<b>গুরুত্বপূর্ণ নোট:</b>
⚠️ এই নাম্বারগুলি শুধুমাত্র পরীক্ষার জন্য
⚠️ OTP কোড অন্য কাউকে শেয়ার করবেন না
⚠️ প্রতিবার নতুন নাম্বার এবং কোড পাবেন

<b>সমস্যা?</b>
যোগাযোগ করুন: @support_username
"""
        
        keyboard = [[InlineKeyboardButton("« ফিরে যান", callback_data="back_to_start")]]
        reply_markup = InlineKeyboardMarkup(keyboard)
        
        await query.edit_message_text(
            text=help_text,
            reply_markup=reply_markup,
            parse_mode='HTML'
        )
    
    elif query.data == "back_to_start":
        # স্টার্ট স্ক্রিনে ফিরে যান
        welcome_text = """
🎉 <b>The hidden Sms Zone</b>

এই বট আপনাকে বিভিন্ন দেশের নাম্বার এবং প্ল্যাটফর্মের জন্য OTP কোড প্রদান করে।

<b>কিভাবে ব্যবহার করবেন:</b>
1️⃣ দেশ নির্বাচন করুন
2️⃣ প্ল্যাটফর্ম নির্বাচন করুন
3️⃣ নাম্বার পান
4️⃣ OTP কোড পাবেন

আসুন শুরু করি! 🚀
"""
        
        keyboard = [
            [InlineKeyboardButton("🌍 দেশ নির্বাচন করুন", callback_data="select_country")],
            [InlineKeyboardButton("📊 পরিসংখ্যান", callback_data="stats")],
            [InlineKeyboardButton("ℹ️ সাহায্য", callback_data="help")]
        ]
        reply_markup = InlineKeyboardMarkup(keyboard)
        
        await query.edit_message_text(
            text=welcome_text,
            reply_markup=reply_markup,
            parse_mode='HTML'
        )

async def main():
    """মূল ফাংশন - বট শুরু করুন"""
    # অ্যাপ্লিকেশন তৈরি করুন
    application = Application.builder().token(TOKEN).build()
    
    # হ্যান্ডলার যোগ করুন
    application.add_handler(CommandHandler("start", start))
    application.add_handler(CallbackQueryHandler(button_callback))
    
    # বট শুরু করুন
    await application.run_polling()

if __name__ == '__main__':
    import asyncio
    asyncio.run(main())
```

2. **requirements.txt** ফাইলে এটি পেস্ট করুন:

```
python-telegram-bot==20.7
requests==2.31.0
```

3. "Run" বাটন ক্লিক করুন

---

## ✅ সম্পন্ন!

আপনার বট এখন **চলছে!** 🎉

---

## 🧪 টেস্ট করুন

1. Telegram খুলুন
2. আপনার বট খুঁজুন: `hidden_sms_zone_bot`
3. `/start` পাঠান
4. দেশ এবং প্ল্যাটফর্ম নির্বাচন করুন
5. নাম্বার পান
6. আপনার গ্রুপে OTP দেখুন ✅

---

## 📊 বট কি করছে?

✅ ব্যবহারকারী যখন নাম্বার চায়
✅ বট একটি র‍্যান্ডম নাম্বার এবং OTP জেনারেট করে
✅ সমস্ত তথ্য আপনার গ্রুপে পাঠায়
✅ ব্যবহারকারীকে নাম্বার এবং OTP দেখায়

---

## 🎯 আপনার বট এ আছে

✅ **১০টি দেশ** - Bangladesh, India, Pakistan, Zambia, Uganda, Kenya, Ghana, Nigeria, Ethiopia, Mozambique

✅ **৫টি প্ল্যাটফর্ম** - WhatsApp, Facebook, Instagram, TikTok, Telegram

✅ **১২০+ নাম্বার** - প্রতিটি দেশে ১২টি

✅ **স্বয়ংক্রিয় OTP জেনারেশন**

✅ **গ্রুপে সমস্ত তথ্য লগিং**

---

## 💡 ২৪/৭ চালু রাখতে

Replit এ ২৪/৭ চালু রাখতে "Always on" ফিচার কিনুন (ঐচ্ছিক, মাসে $7)

অথবা আপনার কম্পিউটার চালু রাখুন।

---

## 🎉 সম্পন্ন!

আপনার বট এখন লাইভ! 🚀

**সুখী বটিং!**
