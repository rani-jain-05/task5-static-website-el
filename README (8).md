# 🌟 Personal Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript. Hosted on GitHub Pages.

## 🚀 Live Demo

Visit the live site: `https://<yourusername>.github.io`

## ✨ Features

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean and professional design with smooth animations
- **Interactive Elements** - Smooth scrolling, mobile navigation, and hover effects
- **Sections Include:**
  - Hero section with call-to-action buttons
  - About section with statistics
  - Projects showcase with cards
  - Skills & technologies display
  - Contact form with validation
  - Social media links
  - Responsive navigation

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Flexbox, Grid, animations
- **JavaScript** - Vanilla JS for interactivity
- **Font Awesome** - Icons
- **GitHub Pages** - Free hosting

## 📁 Project Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── styles.css          # CSS stylesheet
├── script.js           # JavaScript functionality
├── README.md           # Project documentation
└── .gitignore         # Git ignore file
```

## 🎨 Customization

### Update Personal Information

1. **Edit `index.html`:**
   - Replace "Your Name" with your actual name
   - Update email, phone, and location in the contact section
   - Add your social media links
   - Update project descriptions and links

2. **Modify Colors in `styles.css`:**
   ```css
   :root {
       --primary-color: #6366f1;    /* Change primary color */
       --secondary-color: #8b5cf6;  /* Change secondary color */
   }
   ```

3. **Add Your Projects:**
   - Replace placeholder project cards in the Projects section
   - Add real project images (replace `.project-placeholder`)
   - Update project titles, descriptions, and links

### Add Your Own Images

To add project images, replace the placeholder divs:

```html
<!-- Replace this: -->
<div class="project-placeholder">
    <i class="fas fa-laptop-code"></i>
</div>

<!-- With this: -->
<img src="path/to/your/image.jpg" alt="Project Name">
```

## 📦 Deployment to GitHub Pages

### Method 1: Using GitHub Web Interface

1. Create a new repository named `<yourusername>.github.io`
2. Upload all files (index.html, styles.css, script.js, README.md)
3. Go to Settings → Pages
4. Select branch: `main`, folder: `/ (root)`
5. Click Save
6. Wait a few minutes and visit `https://<yourusername>.github.io`

### Method 2: Using Git CLI

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Portfolio website"

# Add remote repository
git remote add origin https://github.com/<yourusername>/<yourusername>.github.io.git

# Push to GitHub
git push -u origin main
```

### Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings**
3. Scroll down to **Pages** section
4. Under "Source", select branch: **main**
5. Select folder: **/ (root)**
6. Click **Save**
7. Your site will be published at `https://<yourusername>.github.io`

## 🔄 Updating Your Site

To update your website after making changes:

```bash
# Stage your changes
git add .

# Commit with a message
git commit -m "Update: Description of changes"

# Push to GitHub
git push origin main
```

GitHub Pages will automatically rebuild and deploy your site within a few minutes.

## 📱 Mobile Responsiveness

The site is fully responsive with breakpoints at:
- **768px** - Tablet devices
- **480px** - Mobile devices

## 🎯 Performance Optimizations

- Minimal external dependencies
- Optimized CSS with modern properties
- Lazy loading for animations
- Mobile-first approach

## 🐛 Troubleshooting

### Site not showing up?
- Wait 5-10 minutes after enabling GitHub Pages
- Check that your repository is named correctly: `<yourusername>.github.io`
- Ensure the main branch has all files
- Check GitHub Pages settings in repository Settings

### Images not loading?
- Make sure image paths are correct
- Use relative paths (e.g., `./images/photo.jpg`)
- Verify images are committed to the repository

### Form not working?
- The contact form currently shows an alert (demo only)
- To make it functional, integrate with services like:
  - [Formspree](https://formspree.io/)
  - [Netlify Forms](https://www.netlify.com/products/forms/)
  - [EmailJS](https://www.emailjs.com/)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your own use!

## 📧 Contact

For questions or suggestions, feel free to reach out:
- Email: your.email@example.com
- GitHub: [@yourusername](https://github.com/yourusername)

## 🙏 Acknowledgments

- Font Awesome for icons
- GitHub Pages for free hosting
- The open-source community

---

**Made with ❤️ and hosted on GitHub Pages**
