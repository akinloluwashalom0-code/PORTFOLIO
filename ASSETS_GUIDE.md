# Assets & Images Guide

To make your portfolio look amazing and less "dry", follow this guide for adding images.

## 📁 Folder Structure

Create this folder structure in your `Port` directory:

```
Port/
├── assets/
│   ├── images/
│   │   ├── profile.jpg
│   │   ├── about-hero.jpg
│   │   ├── project1.jpg
│   │   ├── project2.jpg
│   │   ├── project3.jpg
│   │   ├── project-brand.jpg
│   │   ├── project-doc.jpg
│   │   ├── project-saas.jpg
│   │   ├── project-photo.jpg
│   │   ├── project-campaign.jpg
│   │   ├── project-brand-launch.jpg
│   │   ├── fitness.jpg
│   │   ├── behind-scenes.jpg
│   │   ├── learning.jpg
│   │   ├── travel.jpg
│   │   ├── community.jpg
│   │   ├── goals.jpg
│   │   ├── lifestyle1.jpg
│   │   ├── lifestyle2.jpg
│   │   ├── lifestyle3.jpg
│   │   ├── moment1.jpg
│   │   ├── moment2.jpg
│   │   ├── moment3.jpg
│   │   ├── moment4.jpg
│   │   ├── moment5.jpg
│   │   └── moment6.jpg
│   └── videos/
│       └── (optional video backgrounds)
└── [other files]
```

## 🖼️ Image Specifications

### Profile Image
- **File:** `profile.jpg`
- **Size:** 400x400px (square, round in CSS)
- **Usage:** Hero section, about page
- **Type:** Professional headshot/portrait

### Project Images
- **Files:** `project-brand.jpg`, `project-doc.jpg`, etc.
- **Size:** 1600x1200px recommended (16:12 ratio)
- **Usage:** Featured projects on projects.html
- **Type:** Screenshots, mockups, or project covers

### Lifestyle Images
- **Files:** `fitness.jpg`, `behind-scenes.jpg`, `learning.jpg`, etc.
- **Size:** 1200x800px recommended (16:10 ratio)
- **Usage:** Lifestyle content sections
- **Type:** Behind-the-scenes, lifestyle moments

### Gallery Moments
- **Files:** `moment1.jpg` through `moment6.jpg`
- **Size:** 600x600px (square)
- **Usage:** Recent moments gallery on lifestyle page
- **Type:** Daily moments, creative process

### Landing Page Preview Images
- **Files:** `lifestyle1.jpg`, `lifestyle2.jpg`, `lifestyle3.jpg`
- **Size:** 600x600px (square)
- **Usage:** Landing page lifestyle preview
- **Type:** Featured lifestyle content

## 🎨 Where Images Go

### index.html (Landing Page)
- **Hero Section:** Logo/profile shows when `profile.jpg` is added
- **Preview Cards:** Show as icons until images are added
- **Projects Preview:** `project1.jpg`, `project2.jpg`, `project3.jpg`
- **Lifestyle Preview:** `lifestyle1.jpg`, `lifestyle2.jpg`, `lifestyle3.jpg`

### about.html (About Page)
- **Hero Section:** `about-hero.jpg` - Large cover image

### work.html (Services Page)
- **No images needed** - Icons represent each service

### projects.html (Projects Page)
- **6 Project Cards:** `project-brand.jpg`, `project-doc.jpg`, `project-saas.jpg`, `project-photo.jpg`, `project-campaign.jpg`, `project-brand-launch.jpg`

### blog.html (Journey Page)
- **No images needed** - Article cards display text

### lifestyle.html (Lifestyle Page)
- **6 Content Cards:** `fitness.jpg`, `behind-scenes.jpg`, `learning.jpg`, `travel.jpg`, `community.jpg`, `goals.jpg`
- **Gallery Section:** `moment1.jpg` through `moment6.jpg`

### contact.html (Contact Page)
- **No images needed** - Form and info only

## 🚀 How to Add Images

1. **Create Folders:**
   ```bash
   mkdir -p assets/images
   ```

2. **Add Your Images:**
   - Save images to `assets/images/` folder
   - Name them exactly as listed above
   - Use JPG or PNG format
   - Compress images for faster loading

3. **The Portfolio Automatically Finds Them:**
   - All HTML files look for images in `assets/images/`
   - If an image is not found, a placeholder icon shows
   - Add images anytime and they'll appear

## 💡 Image Tips

### Quality
- Use high-quality images (at least 1920px wide for hero images)
- Minimum 72 DPI for web
- Compress with tools like TinyPNG or ImageOptim

### Consistency
- Keep consistent color grading/editing
- Same lighting style across similar images
- Maintain consistent composition

### Fast Loading
- Compress images to 200-500KB each
- Use progressive JPGs
- Consider WebP format for modern browsers

### Lazy Loading
- Images already have lazy loading built in
- Add more images without performance hit

## 🎬 Video Option (Optional)

You can add background videos to sections:

1. Create `assets/videos/` folder
2. Add MP4 video files
3. Update HTML to reference videos

Example:
```html
<video autoplay muted loop>
    <source src="assets/videos/hero.mp4" type="video/mp4">
</video>
```

## 📸 Getting Images

### For Professionals:
- **Stock Photos:** Unsplash, Pexels, Pixabay (free)
- **Professional Shots:** Hire photographer
- **Mockups:** Create with Figma, Mockup Generator

### For Beginners:
- **Your Own Photos:** Use smartphone (modern phones take great photos!)
- **Screenshots:** Use screen recording for project showcases
- **Design Tools:** Canva, Adobe Express for graphics

## ✨ Making It Less Dry

To make your portfolio visually rich:

1. **Use Multiple Image Types:**
   - Professional headshots
   - Project mockups/screenshots
   - Lifestyle/behind-the-scenes
   - Process documentation

2. **Consistent Editing:**
   - Color grade all images similarly
   - Use consistent filters/presets
   - Maintain lighting consistency

3. **Strategic Placement:**
   - Hero images catch attention first
   - Project images showcase skills
   - Lifestyle images add personality
   - Gallery shows your range

4. **Visual Hierarchy:**
   - Large hero images draw focus
   - Smaller project previews support
   - Gallery provides depth

5. **Storytelling Through Images:**
   - Show your creative process
   - Include behind-the-scenes moments
   - Display real project results
   - Share lifestyle/personality moments

## 🔄 Updating Images Later

You can update images anytime:
1. Replace old image file with new one (keep same name)
2. Refresh browser (Ctrl+Shift+R)
3. New image appears instantly

## 🎯 Priority

**Start with:**
1. Profile image (for hero section)
2. Project images (2-3 at minimum)
3. Lifestyle images (at least 1)

**Then add:**
4. About hero image
5. More project images
6. Complete gallery images

---

**Pro Tip:** Even with placeholder icons, your portfolio looks professional. Add images gradually as you have them ready. Don't let perfect be the enemy of done!
