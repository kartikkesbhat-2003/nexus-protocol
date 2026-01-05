# Nexus Protocol - Gaming Showcase Website

A fully static, single-page gaming showcase website built with React, Three.js, and Tailwind CSS. This is a purely presentational website with no dynamic logic, state management, or user interactions - all elements are decorative.

## 🚀 Features

- **Full-screen 3D Hero Section**: Continuously animated procedural Three.js geometry with cinematic lighting
- **Game Overview Section**: Explains the game concept, world, and objectives
- **Gameplay Features Section**: Detailed feature cards describing mechanics, modes, and progression
- **Technology Section**: Describes visuals, performance, and design philosophy
- **Responsive Design**: Optimized for all screen sizes
- **Glassmorphism UI**: Modern glass-effect panels with zinc-based dark theme
- **Smooth Scrolling**: Seamless navigation between sections

## 🛠️ Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **Three.js** - 3D graphics via `@react-three/fiber` and `@react-three/drei`
- **Tailwind CSS** - Utility-first CSS framework
- **Zinc Dark Theme** - Base color palette (zinc-900, zinc-800, zinc-700)
- **Accent Colors** - Cyan, Violet, and Emerald for highlights and glows

## 📦 Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd "C:\Users\karti\Desktop\New folder"
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **Open your browser:**
   Navigate to `http://localhost:5173` (or the port shown in the terminal)

## 🏗️ Build for Production

To create a production build:

```bash
npm run build
```

The built files will be in the `dist` directory. You can preview the production build with:

```bash
npm run preview
```

## 📁 Project Structure

```
.
├── index.html              # HTML entry point
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite configuration
├── tailwind.config.js      # Tailwind CSS configuration
├── postcss.config.js       # PostCSS configuration
├── src/
│   ├── main.jsx           # React entry point
│   ├── App.jsx            # Main app component
│   ├── index.css          # Global styles and Tailwind imports
│   └── components/
│       ├── HeroSection.jsx        # 3D hero with animated geometry
│       ├── GameOverview.jsx       # Game concept and world section
│       ├── GameplayFeatures.jsx   # Features and mechanics section
│       ├── TechnologySection.jsx  # Tech and design section
│       └── Footer.jsx             # Footer component
└── README.md              # This file
```

## 🎨 Design System

### Color Palette

- **Base Colors**: Zinc-900 (background), Zinc-800 (panels), Zinc-700 (borders)
- **Accent Colors**: 
  - Cyan (#06b6d4) - Primary highlights
  - Violet (#8b5cf6) - Secondary accents
  - Emerald (#10b981) - Tertiary accents

### Components

- **Glass Panels**: Glassmorphism effect with backdrop blur and semi-transparent backgrounds
- **Glow Effects**: Custom CSS shadows for accent-colored glows
- **3D Scene**: Procedural torus knot geometry with animated rotation and scaling

## 🎮 Sections

1. **Hero Section**: Full-screen 3D scene with animated procedural geometry, cinematic lighting, and static title overlay
2. **Game Overview**: Three-card layout explaining game concept, world, and mission objectives
3. **Gameplay Features**: Grid of feature cards with mechanics, modes, and progression system
4. **Technology Section**: Technical details about graphics, performance, and design philosophy
5. **Footer**: Minimal footer with studio information

## ⚙️ Performance Optimizations

- Three.js scene uses performance settings (`min: 0.5`)
- Dynamic pixel ratio based on device capabilities
- Efficient geometry reuse
- Optimized particle systems
- CSS transforms for smooth animations

## 📝 Notes

- This is a **fully static** website with no dynamic functionality
- All buttons and links are decorative only (no click handlers)
- No state management or user interactions
- All animations are CSS-based or Three.js frame loops
- The 3D scene uses procedural geometry (no external 3D models)

## 🔧 Development

The project uses:
- **Vite** for fast HMR (Hot Module Replacement)
- **React Fast Refresh** for component updates
- **Tailwind JIT** for optimized CSS generation

## 📄 License

This project is a showcase/demo. All rights reserved.

---

Built with ❤️ using React, Three.js, and Tailwind CSS

