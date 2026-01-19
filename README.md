# B.Sampreeth | Personal Portfolio

A professional, modern portfolio website designed for CSE students and aspiring AI/ML engineers.

## 👤 About

**B.Sampreeth**
- CSE Student at Amrita Vishwa Vidyapeetham, Bangalore
- 4th Semester | CGPA: 8.08
- Aspiring AI/ML Engineer
- Focus: Building AI Agents and working with cutting-edge GenAI tools

## ✨ Features

- Fully responsive design (mobile-first)
- Dark mode support (system preference detection)
- SEO optimized with meta tags and sitemap
- Accessible (ARIA labels, keyboard navigation, screen reader support)
- Fast loading with Tailwind CSS via CDN
- Smooth scroll animations
- Contact form ready for integration
- Lighthouse friendly

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Semantic markup |
| Tailwind CSS | Utility-first styling |
| JavaScript | Interactions & functionality |
| GitHub Pages | Deployment |

## 📁 Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── css/
│   └── main.css       # Custom styles & animations
├── js/
│   └── main.js        # JavaScript functionality
├── assets/            # Images, favicon (to be added)
├── robots.txt         # SEO configuration
├── sitemap.xml        # SEO structure
├── .gitignore         # Git exclusions
└── README.md          # This file
```

## 🚀 Deployment

### GitHub Pages

1. Create a new repository named `portfolio` on GitHub
2. Push all files to the repository
3. Go to Settings > Pages
4. Source: Deploy from a branch
5. Branch: `main` / `root`
6. Visit: `https://sampreethballani.github.io/portfolio/`

### Netlify

1. Go to [netlify.com](https://netlify.com)
2. Drag and drop the folder
3. Get instant deployment

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel` in project directory

## 🔧 Customization

### Update Colors
Edit the Tailwind config in `index.html`:

```html
<script>
    tailwind.config = {
        theme: {
            extend: {
                colors: {
                    primary: {
                        // Your color palette
                    }
                }
            }
        }
    }
</script>
```

### Add Resume
1. Place your PDF resume in `/assets/resume.pdf`
2. Uncomment the resume download link in `index.html`

### Add Profile Picture
1. Add your photo to `/assets/profile.jpg`
2. Update the hero section in `index.html`:

```html
<img src="/assets/profile.jpg" alt="B.Sampreeth" class="w-32 h-32 rounded-full">
```

## 📧 Contact

- Email: [ballnisampreeth@gmail.com](mailto:ballnisampreeth@gmail.com)
- LinkedIn: [ballani-sampreeth-53606b34b](https://www.linkedin.com/in/ballani-sampreeth-53606b34b/)
- GitHub: [Sampreethballani](https://github.com/Sampreethballani)

## 📊 Performance Metrics

Target Lighthouse scores:
- Performance: 95+
- Accessibility: 100
- Best Practices: 95+
- SEO: 100

## 📝 License

Free to use for personal portfolios.

## 🙏 Acknowledgments

Built with HTML, CSS (Tailwind), and vanilla JavaScript.
---

**Note:** This is my first web development project. More AI/ML projects coming soon!
