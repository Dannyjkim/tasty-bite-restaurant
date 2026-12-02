# Tasty Bite Restaurant — GitHub Pages Version

This is a static restaurant website made with HTML, CSS and JavaScript. It does **not** require XAMPP, PHP, MySQL or a backend server.

## Features
- Responsive restaurant homepage
- Menu categories and food cards
- Shopping cart with quantity controls
- Checkout form that prepares an order in WhatsApp
- About and contact sections
- Works as a GitHub Pages static site

## 1. Customize the website first
Open `assets/script.js`:
- Change `WHATSAPP_NUMBER` to your restaurant's WhatsApp number in international format without `+`. Example: `254712345678`.
- Edit the `menuItems` list to change food names, descriptions, prices and image URLs.

Open `index.html`:
- Change the demo phone number `+254 700 000 000`.
- Change restaurant name, opening hours and location details.

## 2. Upload to GitHub
1. Sign in at https://github.com.
2. Click **New repository**.
3. Name it `tasty-bite-restaurant` (or another name).
4. Set it to **Public** and create the repository.
5. Click **Add file → Upload files**.
6. Upload `index.html`, the `assets` folder and `README.md` (upload the contents, not the ZIP file alone).
7. Click **Commit changes**.

## 3. Publish with GitHub Pages
1. Open your repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**.
5. Click **Save**.
6. Wait a few minutes. GitHub will show your public website address in the Pages section.

## Ordering and limitations
The cart works in the visitor's browser. On checkout, the website opens WhatsApp with the order details filled in; the customer must press Send in WhatsApp. This static GitHub Pages version does not save orders in a central database, provide a secure admin dashboard, or process M-Pesa payments. Those features need a backend or third-party service.

## Image and font note
Food and hero photos are loaded from Unsplash, and fonts from Google Fonts. For the images/fonts to load, visitors need an internet connection. Replace demo images with photos you have permission to use.
