# VoiceIT - Voice Technology Platform with AI Chatbot

A modern voice technology platform built with Next.js 15, React 19, and integrated with an intelligent AI chatbot powered by Google Gemini 2.0 Flash.

## 🚀 Features

### Core Platform
- **Modern Tech Stack**: Next.js 15, React 19, TypeScript
- **Beautiful UI**: Tailwind CSS with shadcn/ui components
- **Responsive Design**: Mobile-first approach with smooth animations
- **Performance**: Optimized for speed and SEO

### AI Chatbot Integration
- **Intelligent Assistant**: Powered by Google Gemini 2.0 Flash
- **VoiceIT Data Analysis**: Understands and analyzes voice recording data
- **Natural Language Processing**: Conversational interface for data queries
- **Real-time Responses**: Instant insights about voice quality, languages, devices
- **Floating UI**: Non-intrusive chat interface that integrates seamlessly

## 🏗️ Architecture

```
VoiceIT Platform
├── Frontend (Next.js 15 + React 19)
│   ├── Main Application
│   ├── VoiceIT Chatbot Component
│   └── Responsive UI Components
├── API Routes (Next.js API)
│   ├── /api/chat - Chatbot conversations
│   ├── /api/database - Data structure info
│   └── /api/health - System health check
└── AI Integration
    └── Google Gemini 2.0 Flash
```

## 🛠️ Tech Stack

- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui components
- **AI**: Google Gemini 2.0 Flash API
- **Deployment**: Vercel-ready configuration
- **Database**: Sample VoiceIT data structure

## 📦 Installation

### Prerequisites
- Node.js 18+ 
- pnpm (recommended) or npm

### Setup
```bash
# Clone the repository
git clone https://github.com/Punyamittal/VoiceIT.git
cd VoiceIT

# Install dependencies
pnpm install

# Run development server
pnpm dev
```

### Environment Variables
Create a `.env.local` file for production:
```bash
# Google Gemini API Key (for production chatbot)
GOOGLE_API_KEY=your_gemini_api_key_here

# Optional: Customize chatbot behavior
NEXT_PUBLIC_CHATBOT_API_URL=/api
```

## 🚀 Development

### Available Scripts
```bash
pnpm dev          # Start development server
pnpm build        # Build for production
pnpm start        # Start production server
pnpm lint         # Run ESLint
```

### Project Structure
```
VoiceIT/
├── app/                    # Next.js 13+ app directory
│   ├── api/               # API routes
│   │   ├── chat/          # Chatbot endpoint
│   │   ├── database/      # Data info endpoint
│   │   └── health/        # Health check
│   ├── components/        # Page-specific components
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Main page
├── components/             # Reusable components
│   ├── ui/                # shadcn/ui components
│   └── VoiceITChatbot.tsx # AI Chatbot component
├── public/                 # Static assets
├── styles/                 # Additional styles
└── vercel.json            # Vercel deployment config
```

## 🤖 Chatbot Features

### What the Chatbot Can Do
- **Data Analysis**: Voice quality scores, recording statistics
- **Language Insights**: Breakdown by language and accent
- **Device Performance**: Analysis by device type and microphone quality
- **Quality Metrics**: Top performers, averages, trends
- **Processing Status**: Overview of recording processing

### Sample Queries
- "What data do you have available?"
- "Show me the top users by voice quality"
- "Analyze recordings by language"
- "What's the device performance like?"
- "Give me quality insights"

### Integration
The chatbot is seamlessly integrated into the main VoiceIT platform:
- **Floating Button**: Non-intrusive chat access
- **Responsive Design**: Works on all screen sizes
- **Theme Support**: Light/dark mode compatibility
- **Customizable**: Position, size, and appearance options

## 🌐 Deployment

### Vercel Deployment
This project is optimized for Vercel deployment:

1. **Connect Repository**: Link your GitHub repo to Vercel
2. **Environment Variables**: Set `GOOGLE_API_KEY` in Vercel dashboard
3. **Auto Deploy**: Every push to main branch triggers deployment
4. **Edge Functions**: API routes run on Vercel's edge network

### Manual Deployment
```bash
# Build the project
pnpm build

# Deploy to Vercel
vercel --prod

# Or deploy to other platforms
pnpm start
```

## 🔧 Customization

### Chatbot Configuration
```tsx
<VoiceITChatbot 
  apiUrl="/api"           // API endpoint
  position="bottom-right" // Position on screen
  theme="light"           // Light or dark theme
  width="400px"           // Chat window width
  height="600px"          // Chat window height
/>
```

### Styling
- **Tailwind CSS**: Easy customization with utility classes
- **shadcn/ui**: Consistent component design system
- **CSS Variables**: Theme-aware styling
- **Responsive**: Mobile-first design approach

## 📊 Data Structure

The chatbot understands VoiceIT data including:
- **User Records**: 100+ voice recording entries
- **Quality Metrics**: Voice quality scores (0.5-1.0)
- **Recording Info**: Duration, file size, language, accent
- **Device Data**: Device type, microphone quality
- **Processing**: Status, confidence scores, word counts

## 🔒 Security

- **API Rate Limiting**: Built-in protection against abuse
- **Input Validation**: Sanitized user inputs
- **CORS Support**: Configurable cross-origin requests
- **Environment Variables**: Secure API key management

## 🚀 Performance

- **Next.js 15**: Latest performance optimizations
- **React 19**: Concurrent features and improved rendering
- **Edge Functions**: Fast API response times
- **Optimized Builds**: Tree-shaking and code splitting
- **CDN Ready**: Static asset optimization

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 🆘 Support

- **Issues**: Create GitHub issues for bugs or feature requests
- **Documentation**: Check the code comments and component props
- **Community**: Join discussions in the repository

## 🔮 Roadmap

- [ ] Real-time voice data integration
- [ ] Advanced analytics dashboard
- [ ] Multi-language chatbot support
- [ ] Voice recording upload and analysis
- [ ] User authentication and personalization
- [ ] Mobile app development

---

**Built with ❤️ using Next.js 15, React 19, and Google Gemini 2.0 Flash**
