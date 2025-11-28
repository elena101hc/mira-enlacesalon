# MIRA - Landing Page

Landing page for MIRA, an AI-powered 24/7 receptionist service for salons.

## 🚀 Features

- Modern, responsive design with Tailwind CSS
- Smooth scroll animations and transitions
- Mobile-first approach
- Optimized for Vercel deployment

## 📦 Tech Stack

- HTML5
- Tailwind CSS (via CDN)
- Vanilla JavaScript
- Google Fonts (Inter)

## 🛠️ Local Development

Simply open `index.html` in your browser or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## 📤 Deployment to Vercel

### Option 1: Deploy via GitHub (Recommended)

1. Push this repository to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/mira-landing.git
   git push -u origin main
   ```

2. Go to [Vercel](https://vercel.com) and sign in with your GitHub account

3. Click "New Project" and import your GitHub repository

4. Vercel will automatically detect it's a static site and deploy it

5. Your site will be live at `https://your-project.vercel.app`

### Option 2: Deploy via Vercel CLI

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Deploy:
   ```bash
   vercel
   ```

3. Follow the prompts to complete deployment

## 📝 Project Structure

```
mira-landing/
├── index.html          # Main HTML file
├── README.md          # This file
├── .gitignore         # Git ignore rules
└── vercel.json        # Vercel configuration
```

## ⚙️ Vercel Configuration

The `vercel.json` file configures Vercel to:
- Serve the static HTML file
- Set proper headers for caching
- Handle routing correctly

## 🔧 Customization

To customize the landing page:

1. Edit `index.html` directly
2. Modify colors, text, and content as needed
3. The Tailwind config is inline in the `<script>` tag
4. Custom CSS is in the `<style>` tag

## 📄 License

© 2024 MIRA. All rights reserved.

