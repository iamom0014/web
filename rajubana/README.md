# Vinayak Glass Emporium Website

A responsive, mobile-first static website built for Vinayak Glass Emporium, a glass and interior design business.

## Features
- **Mobile-first Design**: Fully responsive across all devices.
- **Single Page Architecture**: Smooth scrolling navigation.
- **Dynamic Gallery**: Built-in lightbox for viewing work.
- **Glass/Interior Aesthetic**: Premium dark teal and gold color palette.
- **SEO Ready**: Semantic HTML and meta tags.
- **WordPress Ready**: Structured for easy theme conversion later.

## Folder Structure
- `index.html`: Main website structure.
- `css/`: Styling files.
- `js/`: Interactivity and logic.
- `images/`: Website assets.

## How to Customize
1. **Contact Info**: Search for `yournumber` and `yourprofile` in `index.html` to update WhatsApp and Instagram links.
2. **About Content**: Update the text in the `#about` section.
3. **Gallery**: Replace the URLs in `js/main.js` with your actual project images.
4. **Form**: Currently simulated. Connect to [Formspree](https://formspree.io/) by updating the `<form>` action attribute.

## Deployment

### Netlify (Recommended)
1. Drag and drop the project folder onto the [Netlify Drop](https://app.netlify.com/drop) page.
2. Your site is live!

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the project root and follow prompts.

## Future WordPress Migration
The HTML is structured with clear section IDs and semantic tags, making it easy to slice into `header.php`, `footer.php`, and `front-page.php` for a custom WordPress theme.
