# Zak Knudson - Portfolio Website

A modern, responsive portfolio website showcasing my projects, skills, and contact information. Built with HTML, CSS, and JavaScript, and deployed on Cloudflare Pages.

## 🌐 About

This is my personal portfolio website where I showcase my work as a first-year student at Thaddeus Stevens College of Technology. The site features a clean, modern design with smooth animations, an intuitive user interface, and a fully functional email contact form.

## ✨ Features

- **Responsive Design**: Fully responsive layout that works seamlessly on desktop, tablet, and mobile devices
- **Interactive Project Cards**: Flip cards displaying project details with hover effects
- **Functional Contact Form**: Working email form using Resend API to send messages directly to my inbox
- **Smooth Navigation**: Clean navigation bar with scroll-to-section functionality
- **Social Media Integration**: Links to Instagram, GitHub, and LinkedIn profiles
- **Modern UI/UX**: Contemporary design with floating shapes and gradient animations
- **Cloudflare Pages Function**: Handles contact form submissions without a separate server

## 🛠️ Technologies Used

### Frontend
- **HTML5**: Semantic markup structure
- **CSS3**: Custom styling with modern features (Grid, Flexbox, animations, gradients)
- **JavaScript**: Interactive elements, form handling, and AJAX requests
- **Ionicons**: Modern icon library
- **Font Awesome**: Additional icon support
- **Devicon**: Developer technology icons
- **Google Fonts (Inter)**: Clean, professional typography

### Contact form
- **Cloudflare Pages Functions**: Serverless endpoint for the contact form
- **Resend API**: Email service for contact form

## 📂 Project Structure

```
Zaks-Portfolio/
├── index.html          # Main HTML file
├── styles.css          # Desktop styles
├── mobile.css          # Mobile responsive styles
├── functions/
│   └── send-email.js   # Cloudflare Pages contact form endpoint
├── _routes.json        # Routes requests to the Pages Function
├── .gitignore          # Git ignore file
├── README.md          # Project documentation
└── assets/            # Images and icons
    └── assets/
        ├── png/       # PNG images (icons, profile photo)
        └── svg/       # SVG graphics
```

## 🚀 Getting Started

### Deploy to Cloudflare Pages

1. In the Cloudflare dashboard, create a Pages project and connect this GitHub repository.
2. Choose **None** as the framework preset, leave the build command empty, and set the build output directory to `.`.
3. In the Pages project settings, add these environment variables for production (and preview deployments, if needed):
   - `EMAIL_USER`: address that should receive contact form submissions
   - `RESEND_API_KEY`: API key from [Resend](https://resend.com)
4. Deploy the project. Cloudflare Pages serves the site from the repository root and deploys `functions/send-email.js` as the `/send-email` endpoint.

The configured Resend sender is `onboarding@resend.dev`. For sending to recipients beyond the Resend account's allowed test recipient, configure a verified sending domain in Resend and update the `from` value in `functions/send-email.js`.

To test locally with Wrangler, run `npx wrangler pages dev .` from the project root and provide the same environment variables.

## 📱 Sections

### Home
- Introduction and hero section
- Social media links
- Professional photo
- Gradient background design

### About Me
- Personal introduction
- Background information
- Education details

### Skills
- HTML5, CSS3, JavaScript
- Python, Java
- Bootstrap, jQuery
- MySQL

### Portfolio
- **Personal Website**: Responsive portfolio (HTML/CSS)
- **Matrix Calculator**: Functional calculator in JavaScript ([View on GitHub](https://github.com/Knudsonzak/Matrix_calculator))
- **Flappy Bird Game**: Interactive Java game ([View on GitHub](https://github.com/Knudsonzak/Flappy-Bird))
- **Ambrosia**: Restaurant website with modern design ([View on GitHub](https://github.com/Knudsonzak/120-Final-Project))

### Contact
- Email: zakknudson6@gmail.com
- Phone: +1 (717) 615-1583
- Location: Lancaster, PA
- Working contact form with email notifications

## 🔒 Environment Variables

Required Cloudflare Pages environment variables:

- `EMAIL_USER`: Email address where contact form submissions are sent
- `RESEND_API_KEY`: API key from Resend for email functionality

## 📧 Contact

Feel free to reach out if you have any questions or suggestions!

- **Email**: zakknudson6@gmail.com
- **GitHub**: [@Knudsonzak](https://github.com/Knudsonzak)
- **Location**: Lancaster, PA

## 🙏 Acknowledgments

- Icons from [Ionicons](https://ionic.io/ionicons) and [Font Awesome](https://fontawesome.com/)
- Fonts from [Google Fonts](https://fonts.google.com/)

**Note**: This portfolio is continuously being updated as I learn new technologies and complete new projects.

© 2026 Zak Knudson. All rights reserved.
