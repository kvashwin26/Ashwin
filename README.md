# Travel & Photography Portfolio

A modern, responsive portfolio website showcasing travel photography and drone cinematography work.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with smooth animations
- **Image Galleries**: Organized sections for travel, photography, and drone work
- **Lightbox**: Full-screen image viewing with captions
- **Contact Form**: Functional contact form with validation
- **Smooth Navigation**: Sticky navbar with smooth scrolling
- **SEO Optimized**: Semantic HTML5 structure with meta tags
- **Performance**: Lazy loading images for faster page loads

## Structure

```
travel-photography-portfolio/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # Complete styling
├── js/
│   └── script.js       # Interactive functionality
├── images/             # Your photo collections
├── assets/             # Additional resources
└── README.md           # This file
```

## Customization

### Adding Your Own Images

1. Replace the placeholder images in the `galleryData` object in `js/script.js` with your actual photos
2. Organize your images in the `images/` folder
3. Update the image paths in the JavaScript file

Example:
```javascript
const galleryData = {
    travel: [
        {
            src: 'images/travel/mountain-sunrise.jpg',
            title: 'Mountain Sunrise',
            category: 'Landscape'
        },
        // Add more images...
    ]
};
```

### Personalizing Content

1. **Hero Section**: Update the hero title and subtitle in `index.html`
2. **About Section**: Modify the about text and add your photo
3. **Contact Information**: Update email, phone, and social media links
4. **Branding**: Change "Travel Lens" to your brand name

### Color Scheme

The main colors used are:
- Primary: `#3498db` (blue)
- Secondary: `#2c3e50` (dark blue-gray)
- Accent: `#667eea` to `#764ba2` (gradient)

You can modify these colors in the `css/style.css` file.

## Deployment

### Local Development

1. Open `index.html` in your browser
2. Or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   ```

### Hosting Options

- **Netlify**: Drag and drop the folder to deploy
- **GitHub Pages**: Push to GitHub and enable Pages
- **Vercel**: Connect your repository
- **Any static hosting service**

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance Features

- Lazy loading for images
- Optimized CSS animations
- Smooth scrolling
- Responsive images
- Minimal JavaScript dependencies

## Contact Form

The contact form includes:
- Client-side validation
- Email format checking
- Success/error notifications
- Mobile-friendly input fields

To make the form functional, you'll need to:
1. Add a backend service (Formspree, Netlify Forms, etc.)
2. Or implement server-side processing

## License

This template is free to use and modify for your portfolio projects.

---

**Note**: Replace the placeholder images and contact information with your actual content to make this portfolio truly yours!
