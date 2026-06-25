# Portfolio Customization Guide

## 🎯 Quick Customization Steps

### Step 1: Basic Information
Open `index.html` and replace the following:

```html
<!-- Find and replace these -->
<h1 class="hero-title">
    Building the Future <br>
    <span class="gradient-text">One Creative Vision</span> at a Time
</h1>
```

With your own tagline.

### Step 2: Personal Information

**Hero Section:**
- Replace "Shalom Akinpelu" with your name
- Update the hero tagline
- Update the hero subtitle with your professional description

**About Section:**
- Update personal story paragraphs
- Modify the statistics (500+ projects, 7+ years, 100+ clients)
- Adjust the narrative to match your background

**Contact Section:**
- Replace `hello@shalom.com` with your email
- Update WhatsApp number (format: country code + number)
- Update social media links (Instagram, TikTok, Twitter, LinkedIn, YouTube)

### Step 3: Customize Services/What I Do

Edit the service cards to match your actual skills. Each card has:
- Icon (Font Awesome)
- Title
- Description

**Icon Reference:** Search Font Awesome icons at https://fontawesome.com

```html
<div class="service-card">
    <div class="service-icon">
        <i class="fas fa-camera"></i>  <!-- Change this icon -->
    </div>
    <h3>Photography</h3>
    <p>Update this description</p>
</div>
```

### Step 4: Add Your Projects

Replace the 6 featured project cards with your actual work:

```html
<div class="project-card">
    <div class="project-image">
        <div class="image-placeholder-large">
            <i class="fas fa-image"></i>
        </div>
    </div>
    <div class="project-info">
        <h3>Your Project Title</h3>
        <p>Description of your project</p>
        <div class="project-tags">
            <span class="tag">Tag1</span>
            <span class="tag">Tag2</span>
        </div>
    </div>
</div>
```

### Step 5: Update Blog Posts

Add your actual blog posts/articles. Update the dates and titles:

```html
<article class="blog-card">
    <div class="blog-date">May 2026</div>
    <h3>Your Article Title</h3>
    <p>Brief description of your article</p>
    <a href="#" class="read-more">Read Article →</a>
</article>
```

### Step 6: Customize Skills & Tools

Update each category with your actual tools:

```html
<div class="skill-category">
    <h3>Your Category Name</h3>
    <div class="skill-items">
        <div class="skill-item">Tool 1</div>
        <div class="skill-item">Tool 2</div>
        <!-- Add more -->
    </div>
</div>
```

### Step 7: Update Statistics

In the About section, update the stats:

```html
<div class="stat-card">
    <h3>500+</h3>
    <p>Projects Completed</p>
</div>
```

## 🎨 Design Customization

### Change Colors

Edit `:root` variables in `styles.css`:

```css
:root {
    --primary-color: #000;        /* Main text color */
    --secondary-color: #fff;      /* Background */
    --accent-color: #4a5568;      /* Secondary text */
    --light-bg: #f8f8f8;          /* Light backgrounds */
    --border-color: #e2e8f0;      /* Borders */
}
```

For dark mode, modify `:root.dark-mode` variables.

### Change Fonts

Replace fonts from Google Fonts:

In `index.html` `<head>`:
```html
<link href="https://fonts.googleapis.com/css2?family=YOUR-FONT-HERE&display=swap" rel="stylesheet">
```

Then update CSS:
```css
.hero-title {
    font-family: 'YOUR-FONT-HERE', sans-serif;
}
```

### Adjust Spacing

Main spacing variables (padding/margins):
- Sections: `padding: 6rem 0;` in `styles.css`
- Content: `max-width: 1200px;` container width
- Gaps: `gap: 2rem;` in grid layouts

### Modify Typography

```css
.section-title {
    font-size: 2.8rem;              /* Heading size */
    font-family: 'Clash Display';   /* Heading font */
}

.hero-subtitle {
    font-size: 1.2rem;              /* Body size */
}
```

## 🖼️ Adding Images

### Replace Placeholder Images

1. **Create Assets Folder** (recommended):
   ```
   Port/
   ├── assets/
   │   ├── images/
   │   ├── projects/
   │   └── profile.jpg
   ```

2. **Update HTML** - Replace placeholders:

   **Profile Image:**
   ```html
   <div class="profile-image">
       <img src="assets/profile.jpg" alt="Your Name">
   </div>
   ```

   **Project Images:**
   ```html
   <div class="project-image">
       <img src="assets/projects/project1.jpg" alt="Project Title">
   </div>
   ```

3. **Update CSS** to handle images properly:

   ```css
   .profile-image img {
       width: 100%;
       height: 100%;
       object-fit: cover;
   }
   ```

## 🚀 Advanced Customization

### Add New Sections

```html
<section class="your-section" id="your-section">
    <div class="section-container">
        <div class="section-header">
            <h2 class="section-title">Your Section Title</h2>
            <p class="section-subtitle">Your subtitle</p>
        </div>
        
        <!-- Your content here -->
        
    </div>
</section>
```

Add to navigation:
```html
<a href="#your-section" class="nav-link">Your Section</a>
```

### Customize Animations

In `script.js`, find animation delays:

```javascript
.forEach((card, index) => {
    card.style.transition = `all 0.6s ease-out ${index * 0.1}s`;  // Adjust delay
});
```

### Change Animation Speed

In `styles.css`:
```css
--transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);  /* Change 0.3s */
```

### Add Parallax Sections

Uncomment or enable parallax in `script.js`:
```javascript
window.addEventListener('scroll', () => {
    const scrollPosition = window.scrollY;
    // Your parallax code
});
```

## 📱 Mobile Optimization

### Test Responsiveness
- Breakpoints: 768px (tablet), 480px (mobile)
- Edit media queries in `styles.css`

### Mobile-Specific Text
For different text on mobile vs desktop:

```html
<span class="desktop-only">Desktop Text</span>
<span class="mobile-only">Mobile Text</span>
```

Add CSS:
```css
.desktop-only { display: none; }
.mobile-only { display: block; }

@media (min-width: 768px) {
    .desktop-only { display: block; }
    .mobile-only { display: none; }
}
```

## 🔍 SEO Optimization

### Update Meta Tags

In `index.html` `<head>`:
```html
<meta name="description" content="Your portfolio description">
<meta name="keywords" content="your, keywords, here">
<meta name="author" content="Your Name">
<meta property="og:title" content="Your Portfolio">
<meta property="og:description" content="Your description">
```

### Add Schema Markup

Add structured data for better SEO:
```html
<script type="application/ld+json">
{
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "Your Name",
    "url": "https://your-domain.com"
}
</script>
```

## 🔐 Contact Form Enhancement

The current form shows a success message. To make it actually send emails:

### Option 1: Formspree (Recommended)
1. Go to https://formspree.io
2. Create account and form
3. Replace form action

### Option 2: Backend Integration
Implement a backend service to handle form submissions.

## 🎯 Performance Tips

### Image Optimization
```html
<img src="image.jpg" alt="description" loading="lazy">
```

### Minify Code
- CSS: Use online minifiers
- JS: Use online minifiers

### Enable Caching
If hosting on static provider, enable browser caching.

## ✅ Final Checklist

- [ ] Updated name in hero and throughout
- [ ] Updated email and social links
- [ ] Changed services to match your skills
- [ ] Added your projects
- [ ] Updated blog/articles
- [ ] Added your tools and software
- [ ] Updated about section with your story
- [ ] Changed colors/fonts if desired
- [ ] Added your images
- [ ] Tested on mobile devices
- [ ] Tested dark mode
- [ ] Updated favicon (if desired)
- [ ] Ready to deploy!

## 📚 Resources

- **Font Awesome Icons**: https://fontawesome.com/icons
- **Google Fonts**: https://fonts.google.com
- **Color Palettes**: https://coolors.co
- **Image Compression**: https://tinypng.com
- **CSS Reference**: https://developer.mozilla.org/en-US/docs/Web/CSS

## 🆘 Common Issues

**Issue**: Images not showing
- **Solution**: Check file paths relative to HTML location

**Issue**: Dark mode not working
- **Solution**: Ensure JavaScript is enabled

**Issue**: Animations lag
- **Solution**: Reduce animation delays or disable on slower devices

**Issue**: Form not submitting
- **Solution**: Use Formspree or implement backend

---

Happy customizing! 🚀
