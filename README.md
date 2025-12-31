# 📝 TextUtils

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-green.svg)
![React](https://img.shields.io/badge/React-18.x-61DAFB.svg?logo=react)
![Made with Love](https://img.shields.io/badge/Made%20with-❤️-red.svg)

A fast and lightweight text analysis tool built with React that provides instant insights into your text content. TextUtils helps writers, developers, and content creators analyze their text with accurate word counts, character statistics, and reading time estimates.

## ✨ Features

- **📊 Word Counter** - Get precise word counts for any text input
- **🔤 Character Analysis** - Track total characters with and without spaces
- **⏱️ Reading Time Estimation** - Calculate estimated reading time based on average reading speed
- **⚡ Real-time Analysis** - Instant results as you type with React state management
- **🎨 Clean Interface** - Modern, responsive UI with React components
- **🚀 Lightweight & Fast** - Optimized React performance with minimal bundle size
- **📱 Responsive Design** - Works seamlessly across desktop, tablet, and mobile devices

## 🎯 Use Cases

- **Content Writers** - Track article length and reading time
- **Social Media Managers** - Ensure posts meet platform character limits
- **Students** - Meet assignment word count requirements
- **Developers** - Analyze text data and code snippets
- **Copywriters** - Optimize content for target audiences
- **Bloggers** - Estimate reading time for blog posts

## 🚀 Demo

[Live Demo](https://vajjipartisatwikraj.github.io/techtutors/) | [Report Bug](https://github.com/vajjipartisatwikraj/techtutors/issues) | [Request Feature](https://github.com/vajjipartisatwikraj/techtutors/issues)

## 📸 Screenshots

![TextUtils Interface]((https://res.cloudinary.com/dpimdnvpr/image/upload/v1767169632/Screenshot_2025-12-31_135522_ffmb4h.png))
*Clean and intuitive text analysis interface*

## 🛠️ Tech Stack

- **Frontend Framework:** React 18.x
- **Language:** JavaScript (ES6+)
- **Styling:** CSS3 with custom styles
- **Components:** Functional components with Hooks
- **State Management:** React useState & useEffect
- **Routing:** React Router (if applicable)
- **Build Tool:** Create React App
- **Package Manager:** npm
- **Version Control:** Git & GitHub
- **Deployment:** GitHub Pages / Vercel / Netlify

## 📦 Installation & Setup

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14.0 or higher) - [Download](https://nodejs.org/)
- **npm** (v6.0 or higher) - comes with Node.js
- **Git** - [Download](https://git-scm.com/)

### Quick Start

1. **Clone the repository**
```bash
git clone https://github.com/vajjipartisatwikraj/techtutors.git
```

2. **Navigate to the project directory**
```bash
cd techtutors
```

3. **Install dependencies**
```bash
npm install
```

4. **Start the development server**
```bash
npm start
```

5. **Open your browser**
```
The app will automatically open at http://localhost:3000
```

### Build for Production

To create an optimized production build:

```bash
npm run build
```

This creates a `build` folder with optimized files ready for deployment.

### Run Tests

```bash
npm test
```

Launches the test runner in interactive watch mode.

## 💻 Usage

### Basic Usage

1. **Enter or paste your text** into the TextForm component
2. **View instant analytics** including:
   - Total word count
   - Character count (with and without spaces)
   - Estimated reading time in minutes
   - Sentence count
3. **Use text transformation features** (if available)
   - Convert to uppercase/lowercase
   - Copy to clipboard
   - Clear text

### Example Analysis

```
Input: "The quick brown fox jumps over the lazy dog. This is a simple text analysis tool built with React."

Output:
- Words: 19
- Characters (with spaces): 102
- Characters (without spaces): 84
- Reading Time: ~6 seconds
- Sentences: 2
```

## 📊 Component Architecture

### Core Components

1. **App.js** - Main application component with routing and state management
2. **NavBar.js** - Navigation bar component for site navigation
3. **TextForm.js** - Main text input and analysis component
4. **About.js** - About page component with project information

### Component Hierarchy

```
App
├── NavBar
├── TextForm
│   ├── Text Input Area
│   ├── Analysis Results
│   └── Action Buttons
└── About
```

## 📂 Project Structure

```
techtutors/
├── public/
│   ├── favicon.ico              # App favicon
│   ├── index.html               # HTML template
│   ├── logo192.png              # App logo (192x192)
│   ├── logo512.png              # App logo (512x512)
│   ├── manifest.json            # PWA manifest
│   └── robots.txt               # SEO robots file
├── src/
│   ├── components/
│   │   ├── NavBar.js           # Navigation component
│   │   ├── TextForm.js         # Text analysis component
│   │   └── About.js            # About page component
│   ├── App.css                 # Main app styles
│   ├── App.js                  # Root component
│   ├── App.test.js             # App tests
│   ├── index.css               # Global styles
│   ├── index.js                # App entry point
│   ├── logo.svg                # React logo
│   ├── reportWebVitals.js      # Performance monitoring
│   └── setupTests.js           # Test configuration
├── .gitignore                   # Git ignore rules
├── package.json                 # Dependencies & scripts
├── package-lock.json            # Dependency lock file
└── README.md                    # Project documentation
```

## 🎨 Key Features Implementation

### Word Count Algorithm
```javascript
const countWords = (text) => {
  if (text.trim().length === 0) return 0;
  return text.trim().split(/\s+/).filter(word => word.length > 0).length;
};
```

### Character Count
```javascript
const charWithSpaces = text.length;
const charWithoutSpaces = text.replace(/\s/g, '').length;
```

### Reading Time Calculation
```javascript
const calculateReadingTime = (wordCount) => {
  const wordsPerMinute = 200;
  const minutes = Math.ceil(wordCount / wordsPerMinute);
  return minutes;
};
```

## 🔧 Available Scripts

### `npm start`
Runs the app in development mode at [http://localhost:3000](http://localhost:3000)

### `npm test`
Launches the test runner in interactive watch mode

### `npm run build`
Builds the app for production to the `build` folder

### `npm run eject`
**Note: this is a one-way operation!**
Ejects from Create React App configuration

## 🎨 Customization

### Modify Theme Colors

Edit `App.css` or `index.css`:
```css
:root {
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --success-color: #28a745;
  --background-color: #ffffff;
  --text-color: #333333;
}
```

### Adjust Reading Speed

In `TextForm.js`, modify the words per minute constant:
```javascript
const WORDS_PER_MINUTE = 200; // Adjust as needed
```

### Add Dark Mode

Implement theme switching in `App.js` using React state and conditional CSS classes.

## 🤝 Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

### How to Contribute

1. **Fork the Project**
2. **Clone your fork**
   ```bash
   git clone https://github.com/your-username/techtutors.git
   ```
3. **Create your Feature Branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
4. **Make your changes and commit**
   ```bash
   git add .
   git commit -m 'Add some AmazingFeature'
   ```
5. **Push to the Branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
6. **Open a Pull Request**

### Development Guidelines

- Follow React best practices and coding standards
- Use functional components with Hooks
- Write clean, readable, and maintainable code
- Add comments for complex logic
- Ensure responsive design across all devices
- Test thoroughly before submitting PR
- Update documentation if needed
- Follow the existing code style and conventions

### Code Style

- Use ES6+ features
- Follow Airbnb React/JSX Style Guide
- Use meaningful variable and function names
- Keep components small and focused
- Implement proper error handling

## 🐛 Bug Reports & Feature Requests

Found a bug or have a suggestion? Please [open an issue](https://github.com/vajjipartisatwikraj/techtutors/issues) with:

**For Bug Reports:**
- Clear and descriptive title
- Steps to reproduce the issue
- Expected vs actual behavior
- Screenshots or GIFs (if applicable)
- Browser/OS information
- Console errors (if any)

**For Feature Requests:**
- Detailed description of the feature
- Use cases and benefits
- Possible implementation approach
- Mockups or examples (if applicable)

## 📈 Roadmap

### Phase 1 - Core Features ✅
- [x] Word counter functionality
- [x] Character analysis
- [x] Reading time estimation
- [x] Responsive design

### Phase 2 - Enhancements
- [ ] Dark mode / Light mode toggle
- [ ] Text case conversion (uppercase/lowercase/title case)
- [ ] Copy to clipboard functionality
- [ ] Text statistics visualization
- [ ] Export analysis results (PDF/CSV)

### Phase 3 - Advanced Features
- [ ] Text sentiment analysis
- [ ] Readability score (Flesch-Kincaid)
- [ ] Keyword density analyzer
- [ ] Grammar and spell checker integration
- [ ] Multi-language support

### Phase 4 - Expansion
- [ ] Progressive Web App (PWA) support
- [ ] Offline functionality
- [ ] Browser extension version
- [ ] Mobile app (React Native)
- [ ] REST API for developers
- [ ] User accounts and history

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 Vajjiparti Satwik Raj

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software...
```

## 👨‍💻 Author

**Vajjiparti Satwik Raj**

Full-Stack Software Engineer | React Developer | Cloud Enthusiast

- 🌐 GitHub: [@vajjipartisatwikraj](https://github.com/vajjipartisatwikraj)
- 💼 LinkedIn: [Connect with me](https://linkedin.com/in/yourprofile)
- 📧 Email: your.email@example.com
- 🌍 Location: Hyderabad, Telangana, India
- 💻 Portfolio: [Your Portfolio Website]

## 🌟 Acknowledgments

- Built with [Create React App](https://create-react-app.dev/)
- Inspired by the need for simple, effective text analysis tools
- Thanks to the React community for excellent documentation and resources
- Special thanks to all contributors who help improve this project
- Icons and emojis from various open-source projects
- Built with ❤️ for developers and content creators worldwide

## 📚 Related Projects

- [React Documentation](https://react.dev/) - Official React docs
- [TextAnalysisTool.NET](https://textanalysistool.github.io) - Advanced text analysis
- [WordCounter.io](https://wordcounter.io) - Online word counting tool
- [Hemingway Editor](http://hemingwayapp.com/) - Text readability checker

## 🧪 Testing

### Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage
npm test -- --coverage

# Run tests in watch mode
npm test -- --watch
```

### Test Coverage

Aim for at least 80% code coverage on core components.

## 🚀 Deployment

### Deploy to GitHub Pages

1. Install gh-pages:
```bash
npm install --save-dev gh-pages
```

2. Add to `package.json`:
```json
"homepage": "https://vajjipartisatwikraj.github.io/techtutors",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
```

3. Deploy:
```bash
npm run deploy
```

### Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Deploy to Netlify

Drag and drop the `build` folder to [Netlify Drop](https://app.netlify.com/drop)

## 💡 Performance Optimization

- Lazy loading components
- Code splitting with React.lazy()
- Memoization with useMemo and useCallback
- Optimized bundle size
- Asset compression
- Service Worker for caching (if PWA enabled)

## 🔒 Security

- No external API dependencies
- Client-side only processing
- No data storage or transmission
- Regular dependency updates
- Security audits with `npm audit`

## 💡 Support

If you find this project helpful, please consider:

- ⭐ **Star this repository** on GitHub
- 🍴 **Fork and contribute** to the project
- 📢 **Share with others** who might benefit
- 🐛 **Report bugs** to help improve the tool
- 💬 **Provide feedback** on new features
- ☕ **Buy me a coffee** (if donation link available)

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/vajjipartisatwikraj/techtutors?style=social)
![GitHub forks](https://img.shields.io/github/forks/vajjipartisatwikraj/techtutors?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/vajjipartisatwikraj/techtutors?style=social)
![GitHub issues](https://img.shields.io/github/issues/vajjipartisatwikraj/techtutors)
![GitHub pull requests](https://img.shields.io/github/issues-pr/vajjipartisatwikraj/techtutors)
![GitHub last commit](https://img.shields.io/github/last-commit/vajjipartisatwikraj/techtutors)

## 📞 Contact

Have questions or suggestions? Feel free to reach out!

- Create an [Issue](https://github.com/vajjipartisatwikraj/techtutors/issues)
- Start a [Discussion](https://github.com/vajjipartisatwikraj/techtutors/discussions)
- Email: your.email@example.com

---

<div align="center">

**Made with 💙 and React by Satwik Raj**

[⭐ Star this repo](https://github.com/vajjipartisatwikraj/techtutors) if you find it useful!

**[⬆ Back to Top](#-textutils)**

</div>
