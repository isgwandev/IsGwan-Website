# Music Producer/DJ Website

A modern, responsive website for music producers and DJs to showcase their gigs, music releases, and connect with fans.

## Features

- 🎵 **Hero Section** - Eye-catching introduction with your name and latest music
- 🎪 **Gigs/Events** - Display upcoming shows with dates, locations, and ticket links
- 🎶 **Music/Blog** - Showcase latest releases with streaming platform links
- 📧 **Mailing List** - Newsletter signup form for fan engagement
- 🔗 **Social Links** - Connect all your social media platforms
- 📱 **Responsive Design** - Works perfectly on all devices
- ⚡ **Fast & Modern** - Built with vanilla HTML, CSS, and JavaScript
- 🚀 **Cloudflare Ready** - Optimized for Cloudflare Pages deployment

## Quick Start

### 1. Customize Your Content

Edit the following files to personalize your website:

#### `index.html`
- Replace "Your DJ Name" with your actual name
- Update gig information in the gigs section
- Add your music releases and streaming links
- Update contact information and social media links

#### `styles.css`
- Customize colors by changing the CSS variables
- Adjust fonts, spacing, and layout as needed
- Modify the gradient backgrounds for your brand

#### `script.js`
- Update form handling for your mailing list service
- Customize notification messages
- Add your own interactive features

### 2. Add Your Images

Replace the placeholder in the hero section:
```html
<div class="hero-placeholder">
    <i class="fas fa-music"></i>
    <p>Your Photo Here</p>
</div>
```

With your actual image:
```html
<img src="your-photo.jpg" alt="Your DJ Name" class="hero-image">
```

### 3. Update Social Media Links

In the footer section, replace the `#` placeholders with your actual social media URLs:

```html
<a href="https://instagram.com/yourusername" class="social-link">
    <i class="fab fa-instagram"></i>
</a>
```

## Deployment to Cloudflare Pages

### Option 1: Direct Upload (Easiest)

1. Go to [Cloudflare Pages](https://pages.cloudflare.com/)
2. Click "Create a project"
3. Choose "Direct Upload"
4. Zip your website files and upload
5. Your site will be live instantly!

### Option 2: GitHub Integration (Recommended)

1. Create a GitHub repository
2. Push your website files to the repository
3. Connect your GitHub repo to Cloudflare Pages
4. Set build settings:
   - **Build command**: Leave empty (no build needed)
   - **Build output directory**: `/` (root directory)
5. Deploy!

### Custom Domain Setup

1. In your Cloudflare Pages dashboard, go to your project
2. Click "Custom domains" → "Set up a custom domain"
3. Enter your domain name
4. Follow the DNS configuration instructions
5. Your site will be live at your custom domain!

## Customization Guide

### Colors

The website uses a modern dark theme with cyan accents. To change colors, edit these CSS variables in `styles.css`:

```css
:root {
    --primary-color: #00d4ff;    /* Main accent color */
    --secondary-color: #ff6b6b;  /* Secondary accent */
    --background-dark: #0f0f23;  /* Dark background */
    --background-light: #1a1a2e; /* Lighter background */
    --text-primary: #ffffff;     /* Main text color */
    --text-secondary: #b0b0b0;   /* Secondary text color */
}
```

### Fonts

The website uses Inter font from Google Fonts. To change fonts:

1. Update the Google Fonts link in `index.html`
2. Change the font-family in `styles.css`

### Adding New Sections

To add a new section (like a photo gallery or testimonials):

1. Add the HTML structure in `index.html`
2. Style it in `styles.css`
3. Add any JavaScript functionality in `script.js`

## Mailing List Integration

The current form shows a success message but doesn't actually send data. To integrate with a real service:

### Option 1: Formspree (Free)
1. Sign up at [Formspree](https://formspree.io/)
2. Get your form endpoint
3. Update the form action in `index.html`:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Option 2: Netlify Forms
1. Deploy to Netlify instead of Cloudflare
2. Add `netlify` attribute to your form
3. Forms are automatically handled

### Option 3: Custom Backend
1. Set up your own server/API
2. Update the form submission in `script.js`
3. Handle the data as needed

## Performance Optimization

The website is already optimized for speed:

- ✅ Minimal JavaScript
- ✅ Optimized CSS
- ✅ Fast loading fonts
- ✅ Responsive images
- ✅ No external dependencies (except Font Awesome)

## Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## File Structure

```
music-website/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## Contributing

Feel free to customize this template for your needs! Some ideas for improvements:

- Add a music player widget
- Include a photo gallery
- Add a blog section
- Integrate with music streaming APIs
- Add analytics tracking

## License

This template is free to use for personal and commercial projects.

## Support

If you need help customizing or deploying your website:

1. Check the [Cloudflare Pages documentation](https://developers.cloudflare.com/pages/)
2. Review the HTML, CSS, and JavaScript comments
3. Test your changes locally before deploying

---

**Happy DJing! 🎧🎵**
