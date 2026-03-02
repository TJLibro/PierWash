# 🚿 Pier Pressure Washing — Website

A fully responsive business website for **Pier Pressure Washing**, Monmouth County NJ.

## 🚀 Deploy to GitHub Pages (Free)

1. **Create a GitHub account** at [github.com](https://github.com) if you don't have one
2. **Create a new repository** — name it exactly: `pier-pressure-washing` (or any name you want)
3. **Upload files** — drag and drop `index.html` into the repository
4. **Enable GitHub Pages:**
   - Go to your repo → **Settings** → **Pages**
   - Under *Source*, select **Deploy from a branch**
   - Select branch: `main`, folder: `/ (root)`
   - Click **Save**
5. Your site will be live at: `https://YOUR-USERNAME.github.io/pier-pressure-washing/`

---

## 📧 Enable Email Notifications (Free via EmailJS)

So you get emailed when someone books:

1. Go to [emailjs.com](https://www.emailjs.com/) → Sign up free
2. **Add a Service:** Connect your Gmail (`pierwashing@gmail.com`)
3. **Create a Template** with this content:
   ```
   Subject: 🚿 New Booking Request - {{service}}
   
   New booking from {{fullName}}
   Phone: {{phone}}
   Email: {{email}}
   Address: {{address}}
   Service: {{service}}
   Preferred Date: {{prefDate}}
   Notes: {{message}}
   ```
4. Open `index.html` and replace these 3 lines near the top of the `<script>`:
   ```js
   const EMAILJS_PUBLIC_KEY  = 'YOUR_PUBLIC_KEY';
   const EMAILJS_SERVICE_ID  = 'YOUR_SERVICE_ID';
   const EMAILJS_TEMPLATE_ID = 'YOUR_TEMPLATE_ID';
   ```
5. Save and re-upload to GitHub — you'll now get emails on every booking!

---

## 🌐 Custom Domain (Optional, ~$10/yr)

Want `www.pierwashingNJ.com` instead of a github.io link?

1. Buy a domain at [namecheap.com](https://namecheap.com) or [domains.google.com](https://domains.google.com)
2. In GitHub Pages settings, add your custom domain
3. In your domain registrar, point DNS to GitHub's IPs:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

---

## 📁 Files
| File | Purpose |
|------|---------|
| `index.html` | Complete website (all-in-one) |

---

## 🛠 Customization

All content is in `index.html`. Easy things to update:
- **Phone number:** Search `9176990229` and replace
- **Email:** Search `pierwashing@gmail.com` and replace
- **Colors:** Edit CSS variables at the top of `<style>` (`:root`)
- **Reviews:** Search for `review-card` sections and edit names/text
- **Services:** Edit the `service-card` div blocks

---

Built for Pier Pressure Washing — Monmouth County, NJ 🌊
