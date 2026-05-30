# Lingo - Premium Translation SaaS

A modern, responsive, and professional Language Translation Tool website built with Node.js, Express, and vanilla JavaScript. Features a sleek dark/light theme UI, voice input, text-to-speech, translation history, and favorites management.

![Lingo Logo](assets/logo.svg)

## Features

- **100+ Languages** - Translate across a massive array of global languages with high-fidelity accuracy
- **Voice Dictation** - Speak naturally and let speech-to-text capture your words with precision
- **Text-to-Speech** - Listen to translations with native accents to perfect pronunciation
- **Translation History** - Automatically save all translations with search and filter capabilities
- **Favorites System** - Star important translations for quick access
- **Dark/Light Theme** - Toggle between elegant dark and light modes with persistent preference
- **Keyboard Shortcuts** - Use Ctrl+Enter to translate quickly
- **Copy to Clipboard** - One-click copy for translated text
- **Responsive Design** - Fully optimized for desktop, tablet, and mobile devices
- **Enterprise Security** - Rate-limited API, Helmet security headers, and CORS protection

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Node.js** | JavaScript runtime environment |
| **Express** | Web server framework with routing and middleware |
| **MyMemory API** | Neural machine translation engine |
| **Vanilla JavaScript** | Frontend interactivity (no frameworks) |
| **CSS Custom Properties** | Dynamic dark/light theme system |
| **Web Speech API** | Voice input and text-to-speech |
| **Helmet** | Security headers for HTTP responses |
| **express-rate-limit** | API rate limiting protection |
| **dotenv** | Environment variable management |

## Project Structure

```
lingo-translation-tool/
├── assets/                  # Static assets
│   ├── icons/
│   │   └── favicon.svg      # Browser tab icon
│   └── logo.svg             # Application logo
├── backend/
│   └── server.js            # Express server with API routes
├── css/
│   └── style.css            # Complete design system (1400+ lines)
├── js/
│   ├── shared.js            # Global UI: theme, nav, toasts, modals
│   ├── home.js              # Home page: animated counters
│   ├── translator.js        # Core translation engine logic
│   ├── history.js           # History page: search, filter, manage
│   ├── favorites.js         # Favorites page: manage saved translations
│   ├── about.js             # About page (placeholder for future)
│   └── contact.js           # Contact form: validation + API submission
├── pages/
│   ├── translator.html      # Main translator workspace
│   ├── history.html         # Translation history viewer
│   ├── favorites.html       # Saved favorites viewer
│   ├── about.html           # About the platform
│   └── contact.html         # Contact form with backend
├── index.html               # Landing page (entry point)
├── package.json             # Dependencies and scripts
├── .env.example             # Environment variable template
├── .gitignore               # Git ignore rules
├── LICENSE                  # MIT license
└── README.md                # Project documentation (this file)
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher)
- npm (comes with Node.js)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/lingo-translation-tool.git
   cd lingo-translation-tool
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables**

   Copy the example environment file and adjust as needed:

   ```bash
   cp .env.example .env
   ```

   The default `.env` file:
   ```
   PORT=3000
   TRANSLATION_API=mymemory
   ```

   **Optional**: Add your email for higher MyMemory API rate limits:
   ```
   MYMEMORY_EMAIL=your-email@example.com
   ```

4. **Start the development server**

   ```bash
   npm run dev
   ```

   Or for production:
   ```bash
   npm start
   ```

5. **Open in browser**

   Navigate to [http://localhost:3000](http://localhost:3000)

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/translate` | Translate text between languages |
| POST | `/api/contact` | Submit contact form messages |

### Translation Request

```json
POST /api/translate
Content-Type: application/json

{
  "text": "Hello World",
  "source": "en",
  "target": "es"
}
```

### Translation Response

```json
{
  "success": true,
  "translatedText": "Hola Mundo",
  "source": "en",
  "target": "es",
  "provider": "mymemory",
  "matchQuality": 100
}
```

## Deployment

### Deploy to Vercel

1. Push your repository to GitHub
2. Import the project in Vercel
3. Set the build command: `npm install`
4. Set the output directory: `.`
5. Add environment variables in Vercel dashboard
6. Deploy

### Deploy to Render / Railway / Heroku

1. Set the start command to: `npm start`
2. Add environment variables in the platform dashboard
3. Deploy from your GitHub repository

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `PORT` | No | `3000` | Server port number |
| `TRANSLATION_API` | No | `mymemory` | Translation provider (currently only `mymemory`) |
| `MYMEMORY_EMAIL` | No | - | Email for higher MyMemory API rate limits |

## Browser Support

- Chrome (recommended for full voice support)
- Firefox
- Safari
- Edge

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

Built with care for breaking language barriers worldwide.
