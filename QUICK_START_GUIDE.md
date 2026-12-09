# 🚀 Manakedy Holdings Website - Quick Start Guide

Welcome to your new premium website! Follow these simple steps to get your website online.

---

## ✅ Step 1: Upload Your Images

1. Open the folder: `assets/images/`
2. Read the file: `UPLOAD_IMAGES_HERE.txt`
3. Upload your business photos using the exact filenames listed
4. **Don't worry if you don't have all images yet** - the website works with placeholders!

**Priority Images:**
- `logo.png` - Your company logo
- `hero-bg.jpg` - Main background image
- `team-1.jpg` - Team photo
- `bartenders-1.jpg` - Bartending team

---

## ✅ Step 2: Update Social Media Links

### Facebook Page URL
Once you have your Facebook page URL, update it in all these files:

**Files to edit:**
- `index.html`
- `about.html`
- `services.html`
- `gallery.html`
- `contact.html`

**What to find and replace:**
```html
<!-- Find this: -->
<a href="#" target="_blank" class="social-icon" title="Facebook - Coming Soon">

<!-- Replace with: -->
<a href="YOUR_FACEBOOK_URL_HERE" target="_blank" class="social-icon" title="Facebook">
```

Your TikTok link is already set up: `@manakedy2` ✅

---

## ✅ Step 3: Test Your Website Locally

### Option A: Double-Click Method
1. Navigate to your website folder
2. Double-click `index.html`
3. It will open in your default browser
4. Test all pages and features

### Option B: Local Server (Recommended)
If you have Python installed:
```bash
# Navigate to website folder in terminal
cd c:\Users\ktebe\OneDrive\Desktop\Work\Manakedi

# Start local server
python -m http.server 8000
```
Then open: `http://localhost:8000`

---

## ✅ Step 4: Deploy Your Website

### Option 1: GitHub Pages (FREE) ⭐ Recommended

1. **Create GitHub Account**
   - Go to: https://github.com
   - Sign up for free

2. **Create New Repository**
   - Click "New Repository"
   - Name it: `manakedy-website` (or any name)
   - Make it Public
   - Don't initialize with README

3. **Upload Your Files**
   - Click "Upload files"
   - Drag ALL your website files and folders
   - Commit changes

4. **Enable GitHub Pages**
   - Go to: Settings > Pages
   - Source: Deploy from branch
   - Branch: main
   - Click Save

5. **Your Website is Live!**
   - URL: `https://yourusername.github.io/manakedy-website`
   - Share this URL with everyone!

### Option 2: Web Hosting Service

If you buy a custom domain (like www.manakedy.co.za):

1. **Choose Hosting Provider:**
   - Afrihost (South African)
   - Bluehost
   - HostGator
   - SiteGround

2. **Upload via FTP:**
   - Get FTP credentials from your host
   - Use FileZilla (free FTP software)
   - Upload all files maintaining folder structure

3. **Point Domain:**
   - Follow your hosting provider's DNS instructions
   - Usually takes 24-48 hours to propagate

---

## ✅ Step 5: After Deployment

### Update Sitemap
Edit `sitemap.xml` and replace `https://manakedy.com` with your actual website URL.

### Test Everything:
- [ ] All pages load correctly
- [ ] Mobile menu works
- [ ] All images display
- [ ] Booking form sends to WhatsApp correctly
- [ ] All buttons and links work
- [ ] Social media links work
- [ ] Gallery filters work
- [ ] Contact form works
- [ ] Test on mobile phone
- [ ] Test on different browsers

---

## 📱 Sharing Your Website

Once live, share your website:

### On WhatsApp:
```
🎉 Exciting News! 🎉

Manakedy Holdings now has a professional website!

Visit us at: [YOUR_WEBSITE_URL]

📱 Book online
🍸 View our services
📸 See our gallery
⭐ Learn about our team

Professional bartending & event services
Any Event. Anytime. Anywhere.

#ManakediHoldings #EventServices #Bartending
```

### On TikTok & Facebook:
Add your website link to your bio/about section!

---

## 🔧 Making Changes

### Updating Text Content:
1. Open HTML files in Notepad or any text editor
2. Find the text you want to change
3. Edit and save
4. Re-upload to your hosting

### Changing Colors:
1. Open `css/style.css`
2. Find the `:root` section at the top
3. Change the color codes
4. Save and re-upload

### Adding New Photos:
1. Upload to `assets/images/` folder
2. Update relevant HTML file with new image path
3. Re-upload files

---

## ⚠️ Important Numbers

**WhatsApp Booking:** +27 71 636 8014  
This number is used throughout the website for:
- Floating WhatsApp button
- Booking forms
- Contact page
- Service inquiry buttons

**Already Set Up:** ✅ All buttons are configured correctly!

---

## 🆘 Troubleshooting

### Images Not Showing?
- Check filenames match exactly (including .jpg vs .png)
- Ensure images are in `assets/images/` folder
- Check file sizes (should be under 2MB)

### Booking Form Not Working?
- Make sure you're testing on a device with WhatsApp installed
- Or test in a web browser (it will open WhatsApp Web)

### Mobile Menu Not Working?
- Clear browser cache
- Test in different browser
- Check if JavaScript is enabled

### Website Not Loading After Upload?
- Check all files uploaded correctly
- Verify folder structure is maintained
- Check for index.html in root directory

---

## 📞 Need Help?

**Website Issues:**
Check the README.md file for detailed documentation

**Business Inquiries:**
- Phone: 071 636 8014
- WhatsApp: +27 71 636 8014

---

## 🎉 You're All Set!

Your professional website is ready to bring in more bookings!

**What You Have:**
✅ 5 fully functional pages
✅ Mobile responsive design
✅ WhatsApp booking integration
✅ Professional gallery
✅ Contact form
✅ SEO optimized
✅ Fast loading
✅ Premium design

**Next Steps:**
1. Upload your images
2. Deploy online
3. Share everywhere
4. Start receiving bookings!

---

**Remember:** This website needs NO technical maintenance. Just upload images and share your URL!

Good luck with your business! 🍸✨

**Manakedy Holdings - Any Event. Anytime. Anywhere.**
