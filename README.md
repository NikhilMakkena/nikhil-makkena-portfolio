# Nikhil Makkena - Data Engineer Portfolio

A modern, creative portfolio website with a data engineering theme featuring animated data stream backgrounds.

## Features

- 🎨 **Modern Design**: Clean, professional design with a data engineering theme
- ✨ **Animated Background**: Dynamic moving data particles and connections
- 📱 **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- 🚀 **Fast & Lightweight**: Pure HTML, CSS, and JavaScript - no frameworks required
- 🎯 **SEO Friendly**: Optimized meta tags and semantic HTML
- ♿ **Accessible**: Built with accessibility in mind

## Sections

1. **Hero**: Eye-catching introduction with animated data visualization
2. **About**: Personal information and statistics
3. **Skills**: Technical skills with animated progress bars
4. **Projects**: Featured projects with tags and links
5. **Experience**: Timeline of professional experience
6. **Contact**: Contact form and social media links

## Getting Started

### Local Development

1. Clone or download this repository
2. Open `index.html` in your web browser
3. That's it! No build process required.

### Hosting

This is a static website that can be hosted on:

- **GitHub Pages**: Free hosting for static sites
- **Netlify**: Drag and drop deployment
- **Vercel**: Fast static site hosting
- **AWS S3**: Simple static website hosting
- **Any web server**: Upload files to your hosting provider

## Customization

### Update Personal Information

1. **Name & Title**: Edit the hero section in `index.html` (lines ~45-50)
2. **About Section**: Update the about text in `index.html` (lines ~95-105)
3. **Stats**: Modify the statistics in the about section (lines ~106-120)
4. **Skills**: Update skill levels in `index.html` (lines ~130-200)
5. **Projects**: Replace project cards with your own projects (lines ~210-320)
6. **Experience**: Update the timeline with your work history (lines ~330-380)
7. **Contact**: Update email and social links (lines ~390-450)

### Update Colors

Edit the CSS variables in `styles.css` (lines ~7-16):

```css
:root {
    --primary-color: #00d4ff;      /* Main accent color */
    --secondary-color: #0099cc;     /* Secondary color */
    --accent-color: #00ff88;        /* Accent color */
    --bg-dark: #0a0e27;            /* Background color */
    /* ... more variables */
}
```

### Add Your Photo

Replace the placeholder in the about section:

1. Add your image to an `images` folder
2. Update the image placeholder div (around line 120) with:
```html
<img src="images/your-photo.jpg" alt="Nikhil Makkena">
```

### Update Social Links

Edit the contact links section (around line 420) with your actual URLs:
- LinkedIn: Already set to your profile
- GitHub: Update with your GitHub URL
- Email: Update with your email address

### Customize Projects

Each project card includes:
- Icon (emoji or SVG)
- Title
- Description
- Technology tags
- Links (external and GitHub)

Update these in the projects section of `index.html`.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- Optimized animations using CSS transforms
- Efficient canvas rendering
- Minimal dependencies
- Fast loading times

## License

Feel free to use this template for your own portfolio!

## Credits

- Fonts: Inter & JetBrains Mono (Google Fonts)
- Icons: Custom SVG icons
- Design: Custom data engineering theme

---

Built with ❤️ for data engineers

