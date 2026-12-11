# Tutoring & Online Courses Website Template — Setup Guide (Hinglish)

**Ek single HTML file** — apne tutoring & online courses ke liye ready-made website. Isme hai:
- Hero section (📚 Pehli demo class FREE ke saath)
- Classes Gallery — photo par click karne se bade mein khulti hai
- Maths (Class 6–12) ₹1,500
- Science (Class 6–12) ₹1,500
- English Grammar & Writing ₹1,200
- Coding for Kids & Teens ₹2,000
- Spoken English ₹999
- NEET / JEE Foundation ₹2,500
- About section + Instagram feed section (6 photos)
- Offers (📚 First Demo Class FREE + 👨‍👩‍👧‍👦 Sibling Discount 10% OFF — example)
- 3 customer reviews (example)
- Booking form (name, phone, service, preferred date, preferred time, batch) → **WhatsApp** par
- Google Maps section (address + Open in Google Maps link)
- Timings (aaj ka din apne aap highlight hota hai) + Open/Closed pill
- Floating WhatsApp button, mobile-friendly, Google ke liye basic SEO (EducationalOrganization schema)

## 1. Apni details bharo — 5 minute

`index.html` ko kisi bhi text editor (Notepad, VS Code) mein kholo aur **Ctrl+H (Find & Replace)** se ye badlo:

| Dhundho (Find) | Badlo (Replace) |
|---|---|
| `[Your Tutoring & Coaching Centre Name]` | Apne business ka naam |
| `[YOUR_WHATSAPP_NUMBER]` | Apna WhatsApp number, country code ke saath, bina `+` ke (jaise `919876543210`) — **ye sabse zaroori hai, warna booking aap tak nahi pahunchega** |
| `[YOUR_PHONE]` | Apna phone number (jaise `9876543210`) |
| `[your_instagram]` | Apna Instagram username |
| `[Your Address]` | Apna address |

**Service prices:** Jo ₹ likhe hain — wo sab **EXAMPLE** hain. Apni asli prices likho.

**Gallery:** Jo service aap nahi dete, use gallery/service se hata do. Jo dete ho, use chhod do.

**Photos:** Gallery / service ki photos apni photos se badalne ke liye:
1. Apni photo ko **base64** mein badlo — https://base64-image.de/ par photo upload karo, "Copy image" dabao.
2. `index.html` mein jis photo ko badalna hai, uske `data:image/jpeg;base64,...` wale hisse ko apni base64 string se replace kar do.
3. Photo size 1200px se zyada chaudi mat rakho (file bhaari ho jayegi).

## 2. Website online karo — Free

**Option A — GitHub Pages (free, 5 minute):**
1. github.com par free account banao → New Repository → naam `tutoring-courses-template` → Public rakho.
2. `index.html` ko repository mein upload karo.
3. Settings → Pages → Branch: `main`, Folder: `/ (root)` → Save.
4. 1 minute mein site live: `https://<aapka-username>.github.io/tutoring-courses-template/`

**Option B — Netlify Drop (free, 1 minute):**
1. app.netlify.com/drop kholo.
2. `index.html` wali folder ko drag-and-drop karo.
3. Turant ek link milega — bas.

## 3. Form check karo

1. Apni live site kholo → booking form bharo (name, phone, service, date, time) → "Enquire on WhatsApp →" dabao.
2. WhatsApp khulna chahiye aur message mein naam, phone, service, date aur time likha hona chahiye.
3. Agar WhatsApp nahi khul raha, to `[YOUR_WHATSAPP_NUMBER]` sahi se replace hua hai ya nahi — dobara check karo.

## 4. Google par dikhane ke liye (optional)

- Google Business Profile (free) par apna business add karo aur usme website ka link dalo.
- Google Maps par listing mein website link dalo — booking badhenge.
- Instagram bio mein bhi website ka link dalo.

---

**File list:** `index.html` (website — ek hi file, sab kuch andar hai) + `README.md` (ye guide).

**Support:** Koi dikkat ho to Web Wala se sampark karein — WhatsApp: 7646000142
