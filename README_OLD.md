# RetireWise

AI-powered pension management platform with real-time chatbot assistance, Monte Carlo simulations, and interactive scenario analysis for retirement planning.

## ✨ Features

- 🤖 **AI Chatbot** - Real-time retirement planning guidance with LLM integration (Mistral/LLaVA)
- 📊 **What-If Simulations** - Monte Carlo analysis and stress testing for portfolio scenarios
- 📈 **Interactive Dashboards** - Role-based analytics for Members, Advisors, and Regulators
- 🔐 **Secure Authentication** - NextAuth.js with JWT and role-based access control
- 💹 **Financial Modeling** - Advanced algorithms for retirement projections and optimization
- 📱 **Responsive UI** - Modern interface built with Next.js 15 and Tailwind CSS

## 🛠️ Tech Stack

**Frontend:** Next.js 15, React, NextAuth.js, Tailwind CSS, Plotly.js  
**Backend:** Node.js, Express, PostgreSQL  
**AI/ML:** LLM Integration (Mistral/LLaVA), Monte Carlo Simulations  
**Security:** JWT, Role-Based Access Control, Helmet, CORS
│   │   ├── models/            # Data models
│   │   ├── utils/             # Utilities
│   │   └── validators/        # Input validation
│   ├── database/              # Database and migrations
│   ├── logs/                  # Audit log files
│   ├── tests/                 # Test suites
│   ├── tools/                 # Development tools
│   ├── app.js                 # Main server file
│   └── package.json           # Backend dependencies
│
├── documentation/             # Centralized documentation
│   ├── backend/              # Backend-specific docs
│   ├── NEXTAUTH-SETUP-COMPLETE.md
│   ├── ADVISOR-DASHBOARD-ENHANCED.md
│   └── PROJECT-SETUP-COMPLETE.md
│
├── testing/                   # Testing materials and results
├── scripts/                   # Project maintenance scripts
├── cleanup-backup/            # Backup of cleaned files
└── package.json              # Root project configuration
```
│   │   │   ├── swagger.js           # OpenAPI 3.0 spec
│   │   │   ├── roles.js             # RBAC definitions
│   │   │   └── database.js          # DB configuration


## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/sahilgoyal7214/MUFG.git
cd MUFG

# Install dependencies
pnpm install
cd frontend && pnpm install && cd ..
cd backend && pnpm install && cd ..

# Start backend (port 4000)
cd backend && pnpm start &

# Start frontend (port 3000)
cd frontend && pnpm dev
```

**Access:** http://localhost:3000  
**API Docs:** http://localhost:4000/api-docs  
**Test Login:** advisor1 / password123

## 📋 Scripts

```bash
# Frontend
cd frontend
pnpm dev                  # Development server
pnpm build                # Production build

# Backend
cd backend
pnpm start                # Production server
node generate-test-token.js [role]  # Generate JWT tokens
```

## ⚙️ Environment Setup

**Frontend (.env.local)**
```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key
BACKEND_URL=http://localhost:4000
```

**Backend (.env)**
```env
PORT=4000
JWT_SECRET=your-secret-key
DATABASE_URL=postgresql://username:password@host:5432/database
LOCAL_LLM_URL=http://localhost:11434/api/generate
```

## 📡 API Endpoints

### 📚 **Interactive API Documentation**
**🚀 Swagger UI**: http://localhost:4000/api-docs
- Test all endpoints directly in your browser
- Complete OpenAPI 3.0 specification
- JWT authentication testing
- Real-time response examples

**📋 API Overview**: http://localhost:4000/api
- Endpoint listing with descriptions
- OpenAPI JSON specification download

### 🔐 **Authentication**
- `POST /api/auth/verify` - Verify JWT token from NextAuth
- `GET /api/auth/me` - Get current authenticated user info

### 👥 **Users** (Role-based access)
- `GET /api/users` - List users (Regulators: all, Advisors: assigned clients)
- `GET /api/users/{userId}` - Get specific user details

### 💼 **Members** (Pension data management)
- `GET /api/members/{memberId}` - Get comprehensive member data
- `PUT /api/members/{memberId}` - Update member information
- `GET /api/members/{memberId}/contributions` - Contribution history
- `GET /api/members/{memberId}/projections` - Retirement projections
- `GET /api/members/{memberId}/dashboard` - Dashboard summary

### 💰 **KPI Calculations** (Your Financial Functions)
- `GET /api/kpi/retirement-age` - Calculate optimal retirement age
- `GET /api/kpi/total-corpus` - Project total retirement corpus
- `GET /api/kpi/retirement-readiness` - Comprehensive readiness score

### 🤖 **Chatbot** (AI-powered pension guidance)
- `POST /api/chatbot/message` - Send message to AI chatbot
- Local LLM integration with intelligent fallback
- Context-aware responses with member data
- Natural language pension advice

### 📊 **Graph Insights** (AI-powered visual analysis)
- `POST /api/graph-insights/analyze` - Analyze graphs and charts with LLaVA
- Base64 image input for pension fund charts
- AI-powered visual data interpretation
- Financial metrics and trend analysis

### 📊 **Analytics** (Business intelligence)
- `GET /api/analytics/dashboard` - Role-based analytics dashboard
- System-wide metrics for regulators
- Client analytics for advisors
- Personal insights for members

### 📋 **Audit Logs** (Compliance & monitoring)
- `GET /api/logs/files` - List available log files
- `GET /api/logs/{type}/{date}` - Get specific logs
- Regulator-only access for compliance

## 🎫 **Testing with JWT Tokens**

### Generate Test Tokens
```bash
cd backend

# Full access (recommended for testing)
node generate-test-token.js regulator

# Limited member access
node generate-test-token.js member

# Advisor access
node generate-test-token.js advisor
```

### Use in Swagger UI
1. Go to `http://localhost:4000/api-docs`
2. Click "Authorize" button (🔓)
3. Enter: `Bearer [your-token]`
4. Test all endpoints with authentication!

### Quick cURL Test
```bash
# Test authentication
curl -H "Authorization: Bearer [TOKEN]" http://localhost:4000/api/auth/me

# Test chatbot
curl -X POST -H "Authorization: Bearer [TOKEN]" \
     -H "Content-Type: application/json" \
     -d '{"message":"How should I plan for retirement?"}' \
     http://localhost:4000/api/chatbot/message

# Test graph analysis
curl -X POST -H "Authorization: Bearer [TOKEN]" \
     -H "Content-Type: application/json" \
     -d '{"base64Image":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgA...","context":{"type":"pension_fund"},"graphType":"performance"}' \
     http://localhost:4000/api/graph-insights/analyze
```

## 🤖 **Local LLM Integration**

### Setup (Optional)
```bash
# Option 1: Ollama with LLaVA for graph analysis
ollama serve --host 0.0.0.0:11434
ollama pull llava

# Option 2: Ollama for chatbot
ollama serve --host 0.0.0.0:5000

# Option 3: LocalAI
docker run -p 5000:8080 localai/localai

# Your LLM server should accept POST requests at /chat
```

### Features
- **Privacy-focused**: All AI processing stays local
- **Intelligent fallback**: Works without LLM server
- **Context-aware**: Uses member data for personalized advice
- **Graph analysis**: Visual interpretation of charts and graphs
- **Response tracking**: Monitor AI vs structured responses

## 🔐 **Role-Based Access Control**

### User Roles
- **REGULATOR**: Full system access, compliance monitoring
- **ADVISOR**: Assigned client data, limited analytics
- **MEMBER**: Personal data only, chatbot access

### Permissions
- Granular permissions for each endpoint
- Data filtering based on user role
- Audit logging for all actions

## 🌟 **Key Features**

### ✅ **Full-Stack Application**
- Modern Next.js 15 frontend with App Router
- Responsive design with Tailwind CSS
- Role-based dashboard system
- Real-time interactive charts and analytics
- Professional UI components with dark mode support

### ✅ **Authentication & Security**
- NextAuth.js integration with JWT sessions
- Role-based access control (Member, Advisor, Regulator)
- Secure API proxy routes with token management
- Session-aware frontend components
- Protected routes and middleware

### ✅ **Production Ready Backend**
- Comprehensive API documentation
- JWT authentication with role-based access
- Input validation and error handling
- Security middleware (Helmet, CORS, rate limiting)
- Audit logging for compliance

### ✅ **Financial Calculations**
- Custom retirement planning algorithms
- Pension projection models
- KPI calculation engine
- Risk assessment tools
- Interactive financial dashboards

### ✅ **AI Integration**
- Local LLM for enhanced chatbot responses
- LLaVA vision model for graph analysis
- Natural language pension guidance
- Context-aware advice generation
- Privacy-focused processing
- Image processing and visual data interpretation

### ✅ **Monitoring & Compliance**
- Structured audit logging
- File-based log storage
- Log management API
- Export capabilities (JSON/CSV)
- Real-time system monitoring

## � **Documentation Files**

- `backend/README.md` - Backend-specific documentation
- `backend/SWAGGER-API-DOCUMENTATION.md` - Complete API reference
- `backend/LOCAL-LLM-INTEGRATION.md` - LLM integration guide
- `backend/LLM-INTEGRATION-COMPLETE.md` - Integration completion summary
- `backend/API-TESTING-TOKENS.md` - JWT testing guide
- `backend/ROLES-DOCUMENTATION.md` - RBAC system details
- `backend/LOGGING-SYSTEM.md` - Audit logging documentation

## 🚀 **Getting Started Checklist**

### ✅ **Frontend Setup (5 minutes)**
1. Clone repository: `git clone https://github.com/sahilgoyal7214/MUFG.git`
2. Install dependencies: `cd MUFG && pnpm install && cd frontend && pnpm install`
3. Start frontend: `pnpm dev`
4. Open application: `http://localhost:3000`
5. Login with test credentials: `advisor1 / password123`

### ✅ **Backend API Setup (5 minutes)**
1. Install backend dependencies: `cd backend && pnpm install`
2. Start backend server: `pnpm start`
3. Generate test token: `node generate-test-token.js regulator`
4. Test API: Open `http://localhost:4000/api-docs`
5. Test authentication in Swagger UI

### ✅ **Full Feature Testing**
1. **Frontend Authentication**: Test login/logout flow with NextAuth
2. **Role-Based Dashboards**: Test Member, Advisor, and Regulator views
3. **Interactive Charts**: Test pension data visualization
4. **Backend API**: Test all endpoints in Swagger UI
5. **Member Data**: Test pension data retrieval and updates
6. **KPI Calculations**: Test financial calculation functions
7. **Chatbot**: Test AI-powered pension guidance
8. **Graph Insights**: Test visual analysis of pension fund charts
9. **Analytics**: Test role-based dashboard data
10. **Audit Logs**: Test compliance monitoring (regulator access)

### ✅ **Optional: Enhanced Features**
1. Set up local LLM server at `localhost:5000/chat` for chatbot
2. Set up LLaVA model at `localhost:11434/api/generate` for graph analysis  
3. Test enhanced chatbot responses in frontend
4. Test graph analysis capabilities
5. Monitor response sources in server logs

### ✅ **Production Deployment**
1. Update environment variables for production
2. Build frontend: `cd frontend && pnpm build`
3. Configure production database
4. Deploy backend API server
5. Deploy frontend application
6. Test full application flow

## 🐳 **Docker Support**

```bash
# Build and run with Docker
docker build -t mufg-backend ./backend
docker run -p 4000:4000 mufg-backend
```

## 🔧 **Development**

### Adding New Endpoints
1. Create route in `backend/src/routes/`
2. Add Swagger documentation with `@swagger` comments
3. Update OpenAPI schemas in `backend/src/config/swagger.js`
4. Test in Swagger UI

### Database Integration
- Azure PostgreSQL configuration ready in `.env`
- Models available in `backend/src/models/`
- Migrations folder: `backend/database/migrations/`

## 👥 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

For support, email support@mufg.com or create an issue on GitHub.

## 📝 License

This project is licensed under the MIT License.

## 🏆 **Project Status**

**✅ COMPLETE**: Production-ready MUFG Pension Insights Full-Stack Application

### **What's Working:**
- 🌐 **Complete Full-Stack Application** with modern UI/UX
- 🔐 **NextAuth.js Authentication** with secure session management
- 📊 **Role-Based Dashboard System** with interactive charts
- 💼 **Professional UI Components** with dark mode support
- 🔗 **Frontend-Backend Integration** with secure API proxy routes
- 🔐 **JWT Authentication** with role-based access control
- 📊 **Complete API Documentation** with interactive Swagger UI
- 🤖 **AI-Enhanced Chatbot** with local LLM integration
- 💰 **Financial Calculation Engine** with custom functions
- 📋 **Audit Logging System** for compliance monitoring
- 🛡️ **Security Features** (Helmet, CORS, rate limiting, validation)
- 🧪 **Testing Tools** with JWT token generation

### **Technology Stack:**
- **Frontend**: Next.js 15, React 19, NextAuth.js, Tailwind CSS, Recharts
- **Backend**: Express.js, Node.js, JWT, Swagger/OpenAPI 3.0
- **Database**: PostgreSQL (production), SQLite (development)
- **AI/ML**: Local LLM integration, LLaVA vision model
- **Security**: Role-based access control, JWT sessions, input validation

### **Ready For:**
- Production deployment with scalable architecture
- Enterprise-level security and compliance
- Multi-tenant pension fund management
- AI-powered financial advisory services
- Real-time analytics and reporting
- Mobile-responsive pension planning tools

**🚀 Access the complete application:**
- **Frontend**: http://localhost:3000 (Login: advisor1/password123)
- **Backend API**: http://localhost:4000/api-docs (Interactive documentation)

### **Next Steps:**
- Deploy to production environment
- Configure production database
- Set up CI/CD pipeline
- Implement additional AI features
- Add mobile applications
- Scale for enterprise deployment
