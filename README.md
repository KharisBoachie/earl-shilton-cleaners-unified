# Earl Shilton Cleaners - Vercel Serverless Backend

## 🚀 Migration to Vercel BaaS

This project has been migrated from Express.js to Vercel's Backend as a Service (BaaS) using serverless functions.

### Architecture

- **Frontend**: React.js (Main Website) + Material-UI Admin Dashboard
- **Backend**: Vercel Serverless Functions (Node.js + TypeScript)
- **Database**: PostgreSQL (Neon.tech)
- **ORM**: Prisma
- **Authentication**: JWT
- **Email**: Nodemailer (Gmail SMTP)

### Project Structure

```
/
├── api/                    # Vercel serverless functions
│   ├── auth/              # Authentication endpoints
│   ├── bookings/          # Booking management
│   ├── reviews/           # Review management
│   ├── dashboard/         # Dashboard analytics
│   └── health.ts          # Health check
├── lib/                   # Shared utilities
│   ├── prisma.ts         # Database client
│   ├── auth.ts           # Authentication helpers
│   └── cors.ts           # CORS middleware
├── utils/                 # Utility functions
│   └── emailService.ts   # Email templates
├── scripts/              # Setup scripts
├── prisma/               # Database schema
├── admin-dashboard/      # Admin dashboard frontend
└── src/                  # Main website frontend
```

### API Endpoints

#### Authentication
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user
- `GET /api/auth/employees` - Get employees (admin)
- `POST /api/auth/employees` - Create employee (admin)

#### Bookings
- `POST /api/bookings` - Create booking (public)
- `GET /api/bookings` - Get bookings (admin)
- `PATCH /api/bookings/[id]/approve` - Approve booking (admin)
- `PATCH /api/bookings/[id]/reject` - Reject booking (admin)

#### Reviews
- `POST /api/reviews` - Submit review (public)
- `GET /api/reviews` - Get reviews (public/admin)

#### Dashboard
- `GET /api/dashboard/overview` - Dashboard statistics (admin)

#### Health
- `GET /api/health` - API health check

### Environment Variables

Required environment variables (set in Vercel dashboard):

```env
DATABASE_URL=postgresql://...
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=7d
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
ADMIN_EMAIL=office@earlshiltoncleaners.co.uk
ADMIN_PASSWORD=Way#maker23
NODE_ENV=production
```

### Development

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Setup environment**:
   ```bash
   cp backend/config.env .env
   ```

3. **Generate Prisma client**:
   ```bash
   npx prisma generate
   ```

4. **Setup admin user**:
   ```bash
   npm run setup
   ```

5. **Start development server**:
   ```bash
   npm run dev
   ```

6. **Start main website**:
   ```bash
   npm start
   ```

7. **Start admin dashboard**:
   ```bash
   cd admin-dashboard && PORT=3002 npm start
   ```

### Deployment

1. **Install Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy**:
   ```bash
   vercel --prod
   ```

4. **Set environment variables** in Vercel dashboard

5. **Setup database**:
   ```bash
   npx prisma db push
   ```

### Key Benefits of Vercel Migration

✅ **Serverless**: Auto-scaling, pay-per-use  
✅ **Global CDN**: Faster response times worldwide  
✅ **Zero Config**: Automatic deployments from Git  
✅ **Built-in SSL**: HTTPS by default  
✅ **Edge Functions**: Reduced latency  
✅ **Monitoring**: Built-in analytics and logging  

### Admin Credentials

- **Email**: office@earlshiltoncleaners.co.uk
- **Password**: Way#maker23

### URLs

- **Main Website**: http://localhost:3000
- **Admin Dashboard**: http://localhost:3002
- **API**: http://localhost:5001/api (dev) / https://your-vercel-domain.vercel.app/api (prod)

### Scripts

- `npm run dev` - Start Vercel development server
- `npm run build` - Build for production
- `npm run deploy` - Deploy to Vercel
- `npm run db:generate` - Generate Prisma client
- `npm run db:push` - Push schema to database
- `npm run db:studio` - Open Prisma Studio
- `npm run setup` - Setup admin user