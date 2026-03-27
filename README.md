# Portfolio Website

A modern, responsive static portfolio website built with HTML and CSS. Perfect for showcasing your projects, skills, and experience.

## Features

✨ **Modern Design** - Clean, minimalist aesthetic with smooth animations
📱 **Fully Responsive** - Works perfectly on desktop, tablet, and mobile devices
🌙 **Dark Mode** - Automatic dark mode support based on system preferences
⚡ **Fast Loading** - Pure HTML/CSS, no dependencies
🔍 **SEO Friendly** - Semantic HTML and meta tags
🎨 **Easy to Customize** - Well-organized code with clear sections

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/portfolio.git
cd portfolio
```

### 2. Edit the Content

Open `index.html` and customize:
- Your name and title in the hero section
- About section with your bio
- Skills and technologies
- Featured projects
- Contact information and social links

Open `styles.css` if you want to adjust colors and styling.

### 3. Deploy to GitHub Pages

**Option A: Using the main branch**
1. Push your changes to GitHub
2. Go to Settings → Pages
3. Select "Deploy from a branch" 
4. Choose "main" branch
5. Your site will be live at: `https://yourusername.github.io/portfolio`

**Option B: Using the docs folder**
1. Create a `/docs` folder in your repo
2. Copy `index.html` and `styles.css` into `/docs`
3. Go to Settings → Pages
4. Select "Deploy from a branch" → `/root/docs`
5. Your site will be live at the same URL

## Customization Guide

### Update Your Information

**In `index.html`:**

1. **Hero Section** (lines 45-51)
   ```html
   <h2 class="hero-title">Hi, I'm Your Name</h2>
   <p class="hero-subtitle">Full Stack Developer & Creative Problem Solver</p>
   ```

2. **About Section** (lines 62-82)
   - Update your bio
   - Add your location, experience, email

3. **Skills Section** (lines 100-135)
   - Add your actual skills and technologies

4. **Projects Section** (lines 153-210)
   - Add your real projects with descriptions
   - Update project links and GitHub URLs
   - Change gradient colors for project images

5. **Contact Section** (lines 223-260)
   - Update email address
   - Add your social media links

### Styling

Edit variables in `styles.css` (lines 15-22):

```css
:root {
    --color-primary: #667eea;        /* Main brand color */
    --color-secondary: #764ba2;      /* Secondary color */
    --color-accent: #f5576c;         /* Accent color */
}
```

### Add More Projects

Copy the project card template in the projects section and paste it again:
```html
<article class="project-card">
    <div class="project-image" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);"></div>
    <div class="project-content">
        <h3>Project Title</h3>
        <p>Description...</p>
        <div class="project-tags">
            <span class="tag">Technology</span>
        </div>
        <div class="project-links">
            <a href="link-to-project" class="project-link">View Project →</a>
            <a href="link-to-github" class="project-link">GitHub →</a>
        </div>
    </div>
</article>
```

## Color Schemes

Pre-made color combinations to try:

**Modern Blue**
```css
--color-primary: #667eea;
--color-secondary: #764ba2;
```

**Tech Green**
```css
--color-primary: #00d4ff;
--color-secondary: #0099ff;
```

**Warm Orange**
```css
--color-primary: #ff6b6b;
--color-secondary: #ff8787;
```

**Professional Purple**
```css
--color-primary: #7c3aed;
--color-secondary: #d946ef;
```

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # Stylesheet
└── README.md          # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Tips

1. **Optimize images** - Use compressed JPG/PNG for project screenshots
2. **Lazy load** - Consider adding lazy loading for images if you add many
3. **Minimize CSS** - The CSS is already minimal, about 15KB

## Adding a Custom Domain

1. Go to GitHub Settings → Pages
2. Under "Custom domain", enter your domain (e.g., `yourname.com`)
3. Update your domain's DNS records to point to GitHub Pages:
   - Add A records pointing to GitHub's IP addresses
   - Or use CNAME pointing to `yourusername.github.io`

[More detailed instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

## Form Handling

The contact form currently shows an alert. For actual form submissions:

**Option 1: Use Formspree**
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <input type="email" name="email" required>
    <textarea name="message" required></textarea>
    <button type="submit">Send</button>
</form>
```

**Option 2: Use EmailJS**
Add the EmailJS script and configure with your service ID.

**Option 3: Use Netlify Forms**
Deploy on Netlify instead for built-in form handling.

## Tips for a Great Portfolio

1. **Quality Over Quantity** - Show 3-5 of your best projects
2. **Tell the Story** - Explain the problem, solution, and impact
3. **Keep It Updated** - Update projects and skills regularly
4. **Link to Live Projects** - Show working demos when possible
5. **Use Real Images** - Add screenshots of your projects
6. **Add Social Proof** - Include testimonials or project stats
7. **SEO Optimization** - Add relevant keywords and descriptions

## License

Free to use and modify for personal or commercial projects.

## Questions?

For help customizing this template or deploying to GitHub Pages, refer to:
- [GitHub Pages Documentation](https://pages.github.com/)
- [HTML Guide](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [CSS Guide](https://developer.mozilla.org/en-US/docs/Web/CSS)

---

**Happy coding! 🚀**
