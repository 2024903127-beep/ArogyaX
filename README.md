# ArogyaX – AI Health Clinic Website

**Product:** ArogyaX AI Health Clinic Booth  
**Powered by:** Udynex Pvt Ltd  
**Tagline:** Smart Health. Real Care.  
**Website:** www.arogyax.in  

---

## 📁 Files in This Package

| File | Description |
|------|-------------|
| `index.html` | Complete website (single-file, all images embedded as base64) |
| `assets/logo_circle.png` | Circular logo (for favicon / external use) |
| `assets/logo_brand.png` | Brand logo strip |
| `assets/booth_main.jpg` | Booth render (hero image) |
| `assets/booth_panels.jpg` | Interior panels image |
| `README.md` | This file |

---

## ✅ Things You Need to Fill / Update

### 1. 🌐 Domain & Hosting
- Register domain: `arogyax.in` (or `www.arogyax.in`)
- Host the `index.html` on any static hosting:
  - **Free options:** Netlify, Vercel, GitHub Pages
  - **Paid (recommended):** AWS S3 + CloudFront, GoDaddy, Hostinger India

### 2. 📜 Legal Pages (Currently Placeholder Links)
Create separate pages for:
- `privacy-policy.html` — Privacy Policy (mention HIPAA, data handling)
- `terms.html` — Terms of Use
- `hipaa-notice.html` — HIPAA Notice of Privacy Practices

### 3. 🏥 Certifications to Add (once obtained)
Update the trust section with your actual certification numbers:

| Certificate | Status | What to Add |
|-------------|--------|-------------|
| **HIPAA Compliance** | [Fill once certified] | Certification number + date |
| **ISO 27001** | [Fill once certified] | Certification body + number |
| **CDSCO License** | [Fill once obtained] | License number |
| **GDPR** | [Fill once assessed] | DPO contact info |
| **CE / FDA** | [For medical devices only] | Device registration numbers |
| **ABDM Integration** | [Fill once registered] | ABDM facility ID |

### 4. 📞 Contact Details (Already Filled)
- Phone: +91 82870 34496 ✅
- WhatsApp: +91 82870 34496 ✅
- Email: 2024903127@dmvs.ac.in ✅
- Address: A94 Dass Garden, Baprola Vihar, New Delhi – 110043 ✅

**ACTION:** Replace email with a professional domain email like `info@arogyax.in` or `contact@udynex.in` before launch.

### 5. 🗺️ Google Maps Embed (Optional Enhancement)
Add a Google Maps embed in the Contact section:
1. Go to maps.google.com → search your address
2. Click Share → Embed a map → Copy the iframe
3. Paste inside the contact section in `index.html`

### 6. 📊 Google Analytics (Recommended for SEO Tracking)
1. Create account at analytics.google.com
2. Get your Measurement ID (G-XXXXXXXXXX)
3. Add before `</head>` tag in index.html:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### 7. 🔍 Google Search Console (For Google Indexing)
1. Go to search.google.com/search-console
2. Add your domain
3. Verify ownership (they'll give you a meta tag — add it in the `<head>` of index.html)
4. Submit sitemap

### 8. 🗂️ Sitemap (Create after domain is live)
Create `sitemap.xml` at your root:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://www.arogyax.in/</loc>
    <lastmod>2026-04-05</lastmod>
    <priority>1.0</priority>
  </url>
</urlset>
```

### 9. 🤖 robots.txt (Create at domain root)
```
User-agent: *
Allow: /
Sitemap: https://www.arogyax.in/sitemap.xml
```

### 10. 🖼️ Favicon
- Convert `assets/logo_circle.png` to `.ico` format at: favicon.io
- Add to `<head>` in index.html:
```html
<link rel="icon" type="image/x-icon" href="/favicon.ico">
<link rel="apple-touch-icon" href="/assets/logo_circle.png">
```

### 11. 📱 Social Media Links (Optional)
Update footer links to your actual pages:
- Instagram: instagram.com/arogyax_clinic
- LinkedIn: linkedin.com/company/arogyax
- Twitter/X: twitter.com/arogyax

---

## 🔍 SEO Already Implemented

The following SEO features are already built into the website:

| Feature | Status |
|---------|--------|
| Meta title & description | ✅ Done |
| Meta keywords | ✅ Done |
| Open Graph tags | ✅ Done |
| Schema.org MedicalOrganization JSON-LD | ✅ Done |
| Canonical URL tag | ✅ Done |
| robots meta tag | ✅ Done |
| Semantic HTML headings (H1, H2, H3) | ✅ Done |
| Alt text on all images | ✅ Done |
| Mobile responsive design | ✅ Done |
| Fast load (single file, compressed images) | ✅ Done |

---

## 🚀 Launch Checklist

- [ ] Register domain (arogyax.in)
- [ ] Upload to hosting
- [ ] Replace email with professional address
- [ ] Add Google Analytics code
- [ ] Verify on Google Search Console
- [ ] Submit sitemap
- [ ] Add favicon.ico
- [ ] Create privacy policy page
- [ ] Fill in actual certification numbers
- [ ] Add Google Maps embed
- [ ] Test on mobile devices
- [ ] Test WhatsApp button works
- [ ] Test contact form sends correctly

---

## 📞 Support Contact

**Udynex Pvt Ltd**  
A94 Dass Garden, Baprola Vihar  
New Delhi – 110043  
Phone: +91 82870 34496  
Email: 2024903127@dmvs.ac.in  

