# Shalom Akinpelu - Premium Personal Portfolio

A modern, luxurious personal portfolio website inspired by Ali Abdaal's design aesthetic. Built with clean, minimal design principles and smooth animations.

## 🎨 Design Features

- **Minimalist Premium UI** - Clean white background with subtle black and grey accents
- **Dark Mode Toggle** - Seamless dark/light mode switching with system preference detection
- **Smooth Animations** - Elegant scroll animations and hover effects throughout
- **Glassmorphism Effects** - Subtle frosted glass effects for modern look
- **Responsive Design** - Mobile-first approach, works beautifully on all devices
- **Premium Typography** - Inter for body text, Clash Display for headings
- **Modern Rounded Corners** - Soft, contemporary aesthetic
- **Sticky Navbar** - Modern navigation with smooth transitions

## 📱 Sections Included

1. **Hero Section** - Bold heading with profile card, tagline, and CTA buttons
2. **About Me** - Personal story with statistics about experience and projects
3. **What I Do** - Interactive service cards for all creative and technical skills
4. **Featured Projects** - Portfolio grid with hover animations and case study links
5. **My Journey** - Blog section with growth, learning, and creative insights
6. **Lifestyle** - Behind-the-scenes content and personal moments
7. **Skills & Tools** - Gear, software, and technology stack
8. **Contact** - Modern contact form and social media links
9. **Footer** - Links and copyright information

## 🚀 Quick Start

1. **Open in Browser**
   - Simply open `index.html` in any modern web browser
   - No build process or dependencies required for basic functionality

2. **Customization**
   - Replace "Shalom Akinpelu" with your name throughout the HTML
   - Update email address in contact section
   - Modify social media links
   - Add your actual images and project details

## ✨ Key Features

### Dark Mode
- Automatic system preference detection
- Persistent user preference (localStorage)
- Smooth theme transitions
- Toggle button in navbar

### Animations
- Fade-up animations on scroll
- Floating profile card
- Hover effects on cards and buttons
- Parallax effect on hero section
- Staggered animations for grid items

### Interactive Elements
- Smooth scroll navigation
- Contact form with success feedback
- Mobile menu toggle
- Scroll-to-top button
- Project hover overlays

### Mobile Responsive
- Optimized for mobile, tablet, and desktop
- Touch-friendly interface
- Mobile menu navigation
- Responsive typography

## 🛠️ Customization Guide

### Change Brand Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #000;
    --secondary-color: #fff;
    --accent-color: #4a5568;
    /* ... */
}
```

### Add Your Images
1. Create an `assets/` or `images/` folder
2. Replace placeholder icons with your actual images
3. Update image paths in HTML

### Modify Content
- **About Section**: Edit personal story and statistics
- **Services**: Update the 7 service cards with your skills
- **Projects**: Add 6 featured projects with descriptions
- **Blog**: Update article titles and dates
- **Skills**: Add your actual tools and technologies
- **Contact**: Update email and social links

### Add More Sections
The structure is modular - simply add new sections following the existing pattern:
```html
<section class="your-section" id="your-section">
    <div class="section-container">
        <div class="section-header">
            <h2 class="section-title">Your Title</h2>
            <p class="section-subtitle">Your subtitle</p>
        </div>
        <!-- Your content -->
    </div>
</section>
```

## 🎯 Performance Tips

1. **Optimize Images** - Use compressed images for faster loading
2. **Lazy Loading** - Consider implementing lazy loading for images
3. **CDN** - Serve Font Awesome and Google Fonts from CDN (already included)
4. **Minification** - Minify CSS and JS for production

## 🔧 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## 📦 File Structure

```
Port/
├── index.html          # Main HTML file with all sections
├── styles.css          # All styling and animations
├── script.js           # JavaScript interactivity
├── README.md           # This file
└── assets/             # (Optional) Your images and media
    ├── images/
    ├── videos/
    └── projects/
```

## 🌐 Deployment

### Static Hosting (Recommended)
- **Vercel**: Zero-config deployment
- **Netlify**: Drag and drop or git integration
- **GitHub Pages**: Free hosting for static sites
- **AWS S3**: Scalable cloud storage

### Simple HTTP Server
For local testing:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js
npx http-server
```

## 📖 Font & Icons

- **Fonts**: Inter (body) and Clash Display (headings) from Google Fonts
- **Icons**: Font Awesome 6.4.0
- Both loaded from CDN - no installation needed

## 🎓 Learning Resources

This portfolio demonstrates:
- Modern CSS with custom properties (CSS variables)
- CSS Grid and Flexbox layouts
- CSS animations and transitions
- JavaScript DOM manipulation
- Intersection Observer API
- localStorage for preferences
- Responsive web design
- Accessibility best practices

## 💡 Tips for Your Portfolio

1. **Keep it Updated** - Update projects and blog regularly
2. **Show Your Work** - Add actual project images and case studies
3. **Be Authentic** - Personal touch makes portfolios memorable
4. **Mobile First** - Ensure everything works on mobile
5. **Fast Loading** - Optimize images and minimize HTTP requests
6. **Clear CTA** - Make it easy for visitors to contact you

## 📝 License

This portfolio template is open source and free to use for personal projects.

## 🤝 Support

For customization help or questions:
- Check the comments in the code
- Review the CSS custom properties
- Explore the HTML structure
- Adjust JavaScript as needed

---

**Made with ❤️ for creative professionals and entrepreneurs**

Last Updated: May 2026
