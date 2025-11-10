# 🤖 Agentcy.one - AI Agent Orchestration Platform

<div align="center">
  <img src="public/agentcy_one_logo_final.png" alt="Agentcy.one Logo" width="200" />
  
  **Free AI Agent Orchestration Platform**
  
  [![Deploy Status](https://img.shields.io/badge/deploy-success-brightgreen)](https://1270f222.agentcy-one.pages.dev)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
  [![Built with React](https://img.shields.io/badge/Built%20with-React-61dafb)](https://reactjs.org/)
  [![Powered by Cloudflare](https://img.shields.io/badge/Powered%20by-Cloudflare-f38020)](https://cloudflare.com/)
</div>

## 🌟 Features

### 🎨 Cyberpunk UI/UX
- **Blade Runner 2049 / Cyberpunk 2077 Aesthetic** - Dark mode with neon glowing elements
- **3D Skeuomorphic Design** - Deep shadows, realistic lighting, and tactile interfaces
- **Glassmorphism Effects** - Frosted glass modals and floating elements  
- **Smooth Animations** - Framer Motion powered micro-interactions
- **Responsive Design** - Works perfectly on all devices

### 🤖 AI Agent Orchestration
- **Multi-Agent Coordination** - Orchestrate multiple AI agents for complex tasks
- **Task Management** - Create, monitor, and manage AI agent workflows
- **Real-time Status** - Live updates on agent execution and results
- **Agent Templates** - Pre-built agent configurations for common use cases

### 🔐 Authentication & Security
- **JWT Authentication** - Secure user sessions with JSON Web Tokens
- **Neural Interface Login** - Cyberpunk-themed authentication experience
- **User Management** - Profile creation and management
- **Session Persistence** - Maintains login state across sessions

### ⚡ Performance & Infrastructure
- **Serverless Architecture** - Built on Cloudflare Workers for global edge deployment
- **Lightning Fast** - Sub-100ms response times worldwide
- **Auto-scaling** - Handles traffic spikes automatically
- **99.9% Uptime** - Cloudflare's enterprise-grade reliability

## 🚀 Live Demo

Experience the platform live: **[https://1270f222.agentcy-one.pages.dev](https://1270f222.agentcy-one.pages.dev)**

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern React with hooks and functional components
- **Vite** - Lightning-fast build tool and development server
- **Framer Motion** - Professional animation library
- **shadcn/ui** - Beautiful, accessible component library
- **Tailwind CSS** - Utility-first CSS framework
- **Custom Cyberpunk Theme** - Hand-crafted CSS with neon effects

### Backend
- **Cloudflare Workers** - Serverless edge computing platform
- **Cloudflare D1** - SQLite-compatible serverless database
- **Cloudflare KV** - Global key-value storage for sessions
- **itty-router** - Lightweight routing for Workers

### Development
- **ESLint** - Code linting and quality checks  
- **Git** - Version control with GitHub integration
- **Wrangler** - Cloudflare development and deployment CLI

## 🏗️ Project Structure

```
agentcy-one/
├── src/
│   ├── components/          # Reusable UI components
│   │   └── ui/             # shadcn/ui components
│   ├── services/           # API and authentication services
│   ├── styles/             # CSS and theme files
│   │   └── cyberpunk.css   # Custom cyberpunk theme
│   ├── App-cyberpunk.jsx   # Main application component
│   └── main.jsx           # React entry point
├── public/                 # Static assets
├── dist/                   # Production build output
└── package.json           # Dependencies and scripts
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Cloudflare account (for deployment)

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/the-lucky-clover/agentcy-one.git
   cd agentcy-one
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open browser**
   Navigate to `http://localhost:5173`

### Production Deployment

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy to Cloudflare Pages**
   ```bash
   wrangler pages deploy dist --project-name=agentcy-one
   ```

## 🎨 Design System

### Color Palette
- **Primary**: Cyan (#00F5FF) - Neural interface blue
- **Accent**: Electric Blue (#0099FF) - Interactive elements
- **Background**: Deep Space (#0A0A0F) - Primary background
- **Secondary**: Dark Navy (#1A1A2E) - Card backgrounds
- **Text**: Cyan Light (#E0F8FF) - Primary text
- **Danger**: Neon Red (#FF0040) - Error states

### Typography
- **Headers**: Orbitron - Futuristic, monospace-style font
- **Body**: Inter - Clean, readable sans-serif
- **Code**: JetBrains Mono - Monospace for technical elements

### Animations
- **Entrance**: Scale + rotate with spring physics
- **Hover**: Lift effects with enhanced shadows
- **Loading**: Smooth rotation and pulse effects
- **Micro-interactions**: Subtle feedback on all interactions

## 📱 Features in Detail

### 🔐 Neural Interface Authentication
- **Jack In**: Cyberpunk-themed login experience
- **System Initialization**: Account creation with sci-fi terminology  
- **3D Modal**: Floating, glassmorphic authentication interface
- **Secure Sessions**: JWT-based authentication with automatic renewal

### 🤖 Agent Dashboard
- **Agent Gallery**: Visual overview of available AI agents
- **Task Monitoring**: Real-time status of running operations
- **Performance Metrics**: Execution time and success rates
- **Agent Marketplace**: Discover and deploy new agent types

### 🎮 Cyberpunk Experience
- **Particle Effects**: Animated background particles
- **Grid Overlay**: Dynamic wireframe grid animations
- **Neon Glows**: Realistic neon lighting effects
- **Holographic Elements**: Prismatic text and UI effects
- **Sound Design**: Optional cyberpunk audio feedback

## 🔧 Configuration

### Environment Variables
```env
# Cloudflare Workers
CLOUDFLARE_API_TOKEN=your_api_token
CLOUDFLARE_ACCOUNT_ID=your_account_id

# Database
D1_DATABASE_ID=your_d1_database_id
KV_NAMESPACE_ID=your_kv_namespace_id

# Authentication  
JWT_SECRET=your_jwt_secret_key
```

### Build Configuration
The project uses Vite for building with optimized settings for production deployment on Cloudflare Pages.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Development Guidelines
1. Follow the existing code style and conventions
2. Use meaningful commit messages
3. Add tests for new features
4. Update documentation as needed
5. Ensure all builds pass before submitting PR

## 🆘 Support

- **Documentation**: Check the `/docs` folder for detailed guides
- **Issues**: Report bugs via GitHub Issues
- **Discussions**: Use GitHub Discussions for questions
- **Email**: Contact the development team

## 🌟 Roadmap

### Upcoming Features
- [ ] Advanced agent orchestration workflows
- [ ] Real-time collaboration features  
- [ ] AI model marketplace integration
- [ ] Mobile app (React Native)
- [ ] Voice interface with speech recognition
- [ ] Advanced analytics and reporting
- [ ] Multi-language support
- [ ] Plugin system for custom agents

---

<div align="center">
  <p><strong>Built with ❤️ by the Agentcy.one Team</strong></p>
  <p>Powered by Cloudflare • React • Modern Web Technologies</p>
</div>