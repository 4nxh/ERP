# UniSync Student ERP

**Live app:** https://erp-nu-five.vercel.app/

UniSync is a student ERP prototype for Noida International University students. It brings the everyday parts of student life into one app: today's classes, attendance, academics, deadlines, notices, fees, syllabus, and a digital ID, with an AI academic co-pilot on top.

The app opens on a student login screen with a student ID and OTP flow, then moves into a dashboard built around the student's day.

## Features

- **Dashboard** with a greeting hero, today's classes, upcoming deadlines, quick actions, and the latest notices
- **Attendance** section showing subject wise attendance and exam eligibility against the 75 percent threshold
- **Academics** page with CGPA, credits earned, semester and subject details, grades, assignments, and syllabus access
- **Notices** for exams, fees, library updates, and placement drives, with read and unread handling
- **Quick actions** for attendance, fee payment, syllabus, support, assignments, and exams, plus cards for hackathons, internships, workshops, and campus events
- **Student profile** with programme, department, semester, and contact details
- **Fees, syllabus, and digital ID** views available as focused modals
- **AI Academic Co-Pilot** chat for help with schedule, study planning, grades, and campus resources, powered by Gemini
- **Personal touches** including dark mode and greetings in English, Hindi, French, Spanish, Chinese, and Arabic

## Current state

UniSync is a front end prototype. The student profile, classes, deadlines, notices, and academics data are mock data in the code, and the OTP login is simulated rather than connected to a real university backend. Some quick action areas are placeholders for future workflows. Connecting it to a real ERP API would turn the same interface into a working student portal.

## Run locally

```bash
npm install
npm run dev
```

To build for production:

```bash
npm run build
```

## Tech stack

- **Frontend:** React, TypeScript, and Vite
- **Styling:** Tailwind CSS with Lucide icons
- **AI:** Google Gemini through the `@google/genai` package
- **Deployment:** Vercel
