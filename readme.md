# DevConnect

DevConnect is a full-stack platform designed to connect **developers, job seekers, and recruiters** in one place. It helps candidates build professional profiles, discover job opportunities, track their skills and progress, generate resumes, and connect with recruiters. Recruiters can create job postings, manage applications, and evaluate candidates.

## ✨ Key Features

### 👨‍💻 For Candidates
- Create and manage professional profiles
- Add skills, projects, education, experience, and certificates
- Browse and apply for jobs
- Connect with other developers and recruiters
- Track skills, learning goals, and activity
- AI-powered career suggestions
- AI-powered ATS score and resume generation
- Resume preview and PDF export
- Candidate ranking and profile analytics
- Notifications and networking

### 🏢 For Recruiters / HR
- HR dashboard
- Create and manage job postings
- Define required skills and requirements
- View and manage applications
- Search and review candidate profiles
- Rank candidates based on job requirements
- View candidate skills, projects, education, and experience

## 🛠️ Tech Stack

**Frontend**
- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- TanStack React Query
- Radix UI
- Framer Motion
- Recharts

**Backend & Database**
- Supabase
- PostgreSQL
- Supabase Authentication
- Supabase Edge Functions

**AI & Utilities**
- Gemini AI
- Lovable AI Gateway
- jsPDF
- html2canvas

## 🔄 Main Modules / Workflow

### Candidate Flow

```text
Sign Up / Login
      ↓
Profile Setup
      ↓
Skills • Projects • Experience • Education
      ↓
Explore Jobs → Apply
      ↓
Analytics • Learning • Ranking
      ↓
AI Resume • ATS Analysis • Career Suggestions
```

### Recruiter Flow

```text
HR Login
    ↓
HR Dashboard
    ↓
Create Job
    ↓
View Applications
    ↓
Review & Rank Candidates
    ↓
Select / Manage Candidates
```

## 📁 Project Structure

```text
DevConnect/
├── public/
├── src/
│   ├── components/
│   ├── contexts/
│   ├── hooks/
│   ├── integrations/
│   ├── lib/
│   └── pages/
├── supabase/
│   ├── functions/
│   └── migrations/
├── package.json
├── vite.config.ts
├── tailwind.config.ts
└── tsconfig.json
```

## 🚀 Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/arshikhan07/DevConnect.git
cd DevConnect
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

Configure the required AI credentials for the Supabase Edge Functions.

### 4. Run the project

```bash
npm run dev
```

The application will be available through the Vite development server.

### 5. Build for production

```bash
npm run build
```

## 📸 Screenshots / Demo

Screenshots and a live demo can be added here.

> Add project screenshots or a deployed application link when available.

## 👥 Team

This project was developed collaboratively by:

- **Arshi Khan**
- **Krishna Rangwani**
- **Aamna Goyal**

## 📄 License

No specific open-source license has currently been included with the project.