# Houzeo Real Estate Platform

A modern real estate platform built with Vue.js 3, featuring property listings, interactive maps, and responsive design.

## 🚀 Features

- **Property Listings**: Browse 100+ property cards with lazy-loaded images
- **Interactive Map**: Leaflet-based map with custom markers and popups
- **Advanced Filtering**: Search by location, price, beds/baths, property type
- **Responsive Design**: Optimized for mobile, tablet, and desktop (1440px+)
- **Modern UI**: Tailwind CSS with Poppins font and smooth animations

## 📋 Prerequisites

Before running this project, make sure you have:

- **Node.js** (version 16.0 or higher)
- **npm** or **yarn** package manager
- **Git** for cloning the repository

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd houzeo-task
```

### 2. Install Dependencies

Using npm:
```bash
npm install
```

Using yarn:
```bash
yarn install
```

### 3. Start Development Server

Using npm:
```bash
npm run dev
```

Using yarn:
```bash
yarn dev
```

The application will be available at `http://localhost:5173`

## 📦 Build for Production

To create a production build:

Using npm:
```bash
npm run build
```

Using yarn:
```bash
yarn build
```

## 🏗️ Project Structure

```
houzeo-task/
├── src/
│   ├── components/
│   │   ├── PropertyCard.vue    # Property listing card component
│   │   └── PropertyMap.vue     # Interactive map component
│   ├── assets/
│   │   ├── houzeo.svg         # Logo
│   │   ├── filter.svg         # Filter icon
│   │   └── edit.png           # Edit icon
│   ├── App.vue                # Main application component
│   ├── main.js               # Application entry point
│   └── style.css             # Global styles
├── public/                   # Static assets
├── package.json             # Dependencies and scripts
└── README.md               # This file
```

## 🎨 Key Technologies

- **Vue.js 3** - Progressive JavaScript framework
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Leaflet** - Interactive map library
- **Poppins Font** - Modern typography via Google Fonts

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px - 1440px
- **Large Desktop**: > 1440px

## 🎯 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit changes (`git commit -am 'Add new feature'`)
4. Push to branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## 📄 License

This project is licensed under the MIT License.