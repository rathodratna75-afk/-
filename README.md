# GANITMITRA – Smart Mathematics Learning & Assessment System

**School:** Zilla Parishad Primary School Tarapur, Taluka Pandharpur, District Solapur, Maharashtra, India  
**Grades:** Grade 1 to Grade 4  
**Stack:** React 18 + TypeScript + Tailwind CSS + Vite + Supabase PostgreSQL + Recharts + jsPDF

## Three Role-Based Portals
1. **Admin / Teacher Portal**
   - Real-time analytics dashboard (KPIs, class-wise performance, topic-wise accuracy, completion donut, top performers, needs-support students)
   - Student, Teacher, Parent, and Parent–Student Relationship CRUD
   - Multilingual Question Bank (English, Marathi, Hindi) with automatic question generation
   - Assignment & Homework builder (MCQ, Fill-in-the-blank, True/False, Number, Table, Subjective; class-wide or specific students; printable worksheets)
   - Manual evaluation of subjective answers with teacher feedback
   - Daily attendance tracking and announcements/notifications
   - Dynamic PDF report cards, class-wise PDF reports, and Excel/CSV export (UTF-8 BOM for Marathi)
2. **Student Portal**
   - Login using Student ID (e.g. `ZPPS-G1-001`) and password/PIN
   - Child-friendly dashboard showing stars, streak, pending homework, completed tasks, and badges
   - Interactive assignment quiz solver with instant auto-evaluation & retry
   - Multiplication Tables Explorer & Challenge (1 to 20)
   - Practice zone: Addition, Subtraction, Multiplication, Division, Place Value, Before/After/Between, Ascending/Descending, Fractions, and Shapes/Geometry (Grades 1–4, Easy/Medium/Hard)
   - Unlockable achievement badges with downloadable **Certificate PDF**
3. **Parent Portal**
   - Secure parent login with multi-child switcher
   - Daily homework, completion status, marks, teacher feedback, attendance, and topic progress chart
   - Notifications for announcements and low-performance alerts (`< 50%`)
   - Downloadable student progress report PDF

## Project Structure
```text
ganitmitra/
├── supabase/
│   ├── schema.sql          # All 18 required + 3 supporting tables, indexes, RLS, RPCs, views
│   ├── seed.sql            # ZPPS Tarapur Grades 1–4 sample curriculum, questions & data
│   └── README.md           # Step-by-step Supabase setup guide
├── src/
│   ├── components/         # PortalShell, AuthLanding, PrintableWorksheet
│   ├── context/            # DataContext (live Supabase + labeled Demo Mode preview)
│   ├── data/               # demoData.ts (in-memory preview only when .env is unset)
│   ├── lib/                # supabase.ts, i18n.tsx, mathGenerator.ts, reports.ts
│   ├── portals/
│   │   ├── admin/          # Analytics, People, QuestionBank, Assignments, Evaluations, Attendance, Announcements
│   │   ├── student/        # Dashboard, Homework solver, Tables 1–20, Practice, Badges, History
│   │   └── parent/         # Multi-child progress, Homework, Charts, Attendance, Notifications
│   ├── types/              # database.ts TypeScript schema types
│   ├── App.tsx
│   └── main.tsx
├── .env.example
└── package.json
```

## Quick Start
1. **Set up Supabase** — Follow [supabase/README.md](./supabase/README.md):
   - Create a Supabase project
   - Run `supabase/schema.sql`, then `supabase/seed.sql` in **SQL Editor**
   - Copy `.env.example` → `.env` and fill `VITE_SUPABASE_URL` & `VITE_SUPABASE_ANON_KEY` (never `service_role`!)
2. **Install & run locally** (requires Node.js LTS):
   ```bash
   npm install
   npm run dev
   ```
   Open `http://localhost:5173`.
3. **Build for production:**
   ```bash
   npm run typecheck
   npm run build
   ```

## Security Highlights
- Row Level Security (RLS) enabled on **every table** in `public`
- Zero recursive RLS — authorization helpers live in unexposed `app_private` schema with `SECURITY DEFINER SET search_path = ''`
- Uses `TO authenticated` + ownership/role predicates (no deprecated `auth.role()` or unsafe `user_metadata` checks)
- Students **cannot** see `correct_answer` before submission (`get_assignment_questions_safe` RPC strips answers during attempts)
- Students **cannot** forge marks — auto-grading runs server-side inside `submit_and_evaluate_assignment` RPC
- Activity audit logs stored in `public.activity_logs`
