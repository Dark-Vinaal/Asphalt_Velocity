## 🏎️ Asphalt Velocity `V2`

- A modern, responsive car enthusiast website built with **React** and **Tailwind CSS**. Showcasing the world's most prestigious automotive brands with stunning visuals and smooth animations.

> Note : This is a `Version 2` of previous `Version 1` - [View V1](https://github.com/Dark-Vinaal/Asphalt_Velocity-V1/)

---

## ✨ Features

- 🎥 **Dynamic Video Hero Carousel** - Auto-rotating video backgrounds showcasing premium cars
- 🎨 **Modern UI/UX** - Beautiful, responsive design with Tailwind CSS
- 🔍 **Brand Search** - Real-time search functionality to find your favorite brands
- 📱 **Fully Responsive** - Optimized for all devices (mobile, tablet, desktop)
- ⚡ **Smooth Animations** - Engaging transitions and hover effects
- 🎯 **Component-Based Architecture** - Clean, maintainable React components
- 📊 **JSON Data Management** - Easy-to-update brand information

---

## 📁 Project Structure

```
asphalt-velocity-v2/
├── public/
│   └── index.html          # HTML entry point
├── src/
│   ├── components/         # React components
│   │   ├── Navbar.jsx     # Navigation bar
│   │   ├── Hero.jsx       # Hero section with video carousel
│   │   ├── BrandCards.jsx # Brand showcase grid
│   │   ├── About.jsx      # About section
│   │   ├── Contact.jsx    # Contact & social links
│   │   └── Footer.jsx     # Footer component
│   ├── brands.json        # Brand data (logos, links, descriptions)
│   ├── App.jsx            # Main app component
│   ├── index.js           # React entry point
│   └── index.css          # Tailwind CSS imports
├── Assets/                # Video files
├── Logos/                 # Brand logo images
├── Brands/                # Individual brand pages
├── tailwind.config.js     # Tailwind configuration
├── postcss.config.js      # PostCSS configuration
└── package.json           # Dependencies
```

---

## 🎨 Customization

### Adding New Brands

Edit `src/brands.json` to add new brands:

```json
{
  "id": 24,
  "name": "Brand Name",
  "logo": "Logos/brand-logo.png",
  "link": "Brands/brand.html",
  "description": "Brand description",
  "color": "#HEXCOLOR"
}
```

### Styling

- Tailwind CSS classes are used throughout
- Custom colors defined in `tailwind.config.js`
- Custom animations in `src/index.css`

---

## 🛠️ Technologies Used

- **React 18** - UI library
- **Tailwind CSS 3** - Utility-first CSS framework
- **Font Awesome** - Icons
- **Google Fonts** - Typography (Poppins, Alex Brush)

---

## 📱 Responsive Breakpoints

- Mobile: `< 640px`
- Tablet: `640px - 1024px`
- Desktop: `> 1024px`

---

## 🎯 Key Components

### Navbar
- Fixed navigation with scroll effects
- Mobile-responsive hamburger menu
- Smooth scroll to sections

### Hero
- Video carousel with auto-rotation
- Manual navigation controls
- Video indicators
- Overlay text animations

### BrandCards
- Search functionality
- Grid layout with hover effects
- Gradient borders
- Responsive card design

### About
- Feature cards with icons
- Animated sections
- Quote block
- Vision statement

### Contact
- Social media links
- Contact button
- Hover tooltips

---

## 🙏 Acknowledgments

- All car brands and logos are the property of their respective owners
- Video assets included for demonstration purposes

> *Built with ❤️ for car enthusiasts*

---

## 📄 License

This project is released under the **Apache License 2.0**,

- ✔ You can use it
- ✔ You can modify it
- ✔ You can share it
- ✔ You can contribute
- ✔ Patent use is protected
- ℹ State any changes you make

---

## 👨‍💻 Author

**Vinaal R**

<p align="left">
  <a href="https://vinaalr.netlify.app/">
    <img src="https://img.shields.io/badge/View_Portfolio-1F0A0D?style=for-the-badge&logo=netlify&logoColor=EF4444" alt="View Portfolio"/>
  </a>
  <a href="https://darkxzz.netlify.app/">
    <img src="https://img.shields.io/badge/Explore_Linktree-1F0A0D?style=for-the-badge&logo=linktree&logoColor=F87171" alt="Explore Linktree"/>
  </a>
  <a href="https://www.linkedin.com/in/vinaal/">
    <img src="https://img.shields.io/badge/Connect_on_LinkedIn-1F0A0D?style=for-the-badge&logo=linkedin&logoColor=DC2626" alt="Connect on LinkedIn"/>
  </a>
  <a href="https://github.com/Dark-Vinaal">
    <img src="https://img.shields.io/badge/Open_GitHub_Profile-1F0A0D?style=for-the-badge&logo=github&logoColor=B91C1C" alt="Follow Me On GitHub Profile"/>
  </a>
</p>

---

> ⭐ *If you found this project useful, consider giving it a star and sharing it with fellow car enthusiasts!*

---
