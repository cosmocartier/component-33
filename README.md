# Nuvoro - Creative Studio Portfolio

A modern, animated portfolio website built with Next.js 15, featuring smooth page transitions, advanced GSAP animations, and a minimalist design for showcasing creative work.

![Nuvoro Portfolio](https://img.shields.io/badge/Next.js-15.3.2-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-19.0.0-blue?style=for-the-badge&logo=react)
![GSAP](https://img.shields.io/badge/GSAP-3.13.0-green?style=for-the-badge)

## 🚀 Features

### ✨ Advanced Animations
- **GSAP Integration**: Smooth, professional animations using GreenSock Animation Platform
- **Text Splitting**: Character, word, and line-based text animations
- **Custom Easing**: Tailored animation curves for natural movement
- **Page Revealer**: Elegant page load animations

### 🔄 Page Transitions
- **Custom View Transitions**: Seamless navigation between pages
- **Clip-path Animations**: Unique geometric transition effects
- **Smooth Routing**: Enhanced user experience with animated page changes

### 📱 Responsive Design
- **Mobile-First**: Optimized for all device sizes
- **Fluid Typography**: Scalable text using viewport units
- **Flexible Layout**: Adaptive grid system

### 🎨 Design System
- **Minimalist Aesthetic**: Clean, modern design
- **Typography-Focused**: Large, bold headings with custom spacing
- **Image Optimization**: Full-width image displays with proper scaling

## 🛠️ Technology Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: JavaScript (JSX)
- **Styling**: CSS Modules + Global CSS
- **Animations**: GSAP 3.13.0
- **Smooth Scrolling**: Lenis 1.3.1
- **Page Transitions**: next-view-transitions 0.3.4
- **Font**: Inter (Google Fonts)

## 📁 Project Structure

```
component-33/
├── public/                 # Static assets
│   ├── hero.jpg           # Home page hero image
│   ├── img1-4.jpg         # Work page project images
│   └── studio.jpg         # Studio page image
├── src/
│   ├── app/               # Next.js App Router pages
│   │   ├── contact/       # Contact page
│   │   ├── studio/        # Studio/about page
│   │   ├── work/          # Work/portfolio page
│   │   ├── globals.css    # Global styles
│   │   ├── layout.js      # Root layout
│   │   └── page.jsx       # Home page
│   ├── components/        # Reusable components
│   │   └── Nav.jsx        # Navigation component
│   └── hooks/             # Custom React hooks
│       └── useRevealer.js # Page reveal animation hook
├── package.json           # Dependencies and scripts
├── next.config.mjs        # Next.js configuration
└── jsconfig.json          # JavaScript configuration
```

## 🚀 Getting Started

### Prerequisites

- **Node.js**: Version 18.17 or higher
- **npm/yarn/pnpm**: Package manager of your choice

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-33
   ```

2. **Install dependencies**
   ```bash
   # Using npm
   npm install

   # Using yarn
   yarn install

   # Using pnpm
   pnpm install
   ```

3. **Run the development server**
   ```bash
   # Using npm
   npm run dev

   # Using yarn
   yarn dev

   # Using pnpm
   pnpm dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to view the application.

## 📦 Available Scripts

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
```

## 🌐 Deployment

### Vercel (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Follow the prompts** to connect your repository and deploy.

### Other Platforms

#### Netlify
1. Connect your repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `.next`
4. Deploy

#### Railway
1. Connect your repository to Railway
2. Set build command: `npm run build`
3. Set start command: `npm start`
4. Deploy

#### DigitalOcean App Platform
1. Connect your repository
2. Set build command: `npm run build`
3. Set run command: `npm start`
4. Deploy

### Manual Server Deployment

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Start the production server**
   ```bash
   npm start
   ```

3. **Environment Variables** (if needed)
   Create a `.env.local` file:
   ```env
   NODE_ENV=production
   ```

## 🔧 Configuration

### Next.js Configuration (`next.config.mjs`)
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Add custom configurations here
};

export default nextConfig;
```

### JavaScript Configuration (`jsconfig.json`)
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

## 🎨 Customization

### Styling
- **Global Styles**: Modify `src/app/globals.css`
- **Page Styles**: Edit individual page CSS modules
- **Color Scheme**: Update CSS custom properties in `:root`

### Animations
- **GSAP Animations**: Modify animation parameters in page components
- **Text Splitting**: Adjust SplitText configurations
- **Easing**: Customize animation curves in `useRevealer.js`

### Content
- **Images**: Replace images in `public/` directory
- **Text**: Update content in page components
- **Navigation**: Modify links in `Nav.jsx`

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🔍 Performance

- **Lighthouse Score**: Optimized for performance, accessibility, and SEO
- **Image Optimization**: Next.js automatic image optimization
- **Code Splitting**: Automatic code splitting by Next.js
- **Bundle Analysis**: Use `npm run build` to analyze bundle size

## 🐛 Troubleshooting

### Common Issues

1. **GSAP Plugins Not Loading**
   - Ensure GSAP plugins are properly registered
   - Check import statements in components

2. **Page Transitions Not Working**
   - Verify `next-view-transitions` is properly configured
   - Check browser support for View Transitions API

3. **Build Errors**
   - Clear `.next` directory: `rm -rf .next`
   - Reinstall dependencies: `npm install`

### Development Tips

- Use React DevTools for component debugging
- Monitor network tab for image loading issues
- Check console for GSAP warnings

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For support and questions:
- Create an issue in the repository
- Contact: studio@nuvoro.com

---

**Built with ❤️ using Next.js and GSAP**
