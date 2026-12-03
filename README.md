# BTech Academic Hub — Working Prototype

A local testing prototype for a general engineering learning portal. It includes:
- Student and faculty account creation
- Demo student, faculty and admin logins
- Role-based navigation
- Study library with search and filters
- Faculty resource publishing and notice publishing
- Local file attachment/download (prototype limit: 2 MB)
- AI Study Tutor powered by Gemini through a server-side API route
- Admin overview of accounts and content

## Requirements
- Node.js 20+ recommended
- VS Code
- Internet connection for installing packages and using Gemini AI

## 1. Open the project
Extract the ZIP, open the `btech-academic-hub` folder in VS Code.

## 2. Install packages
Open the VS Code terminal in the project folder and run:

```bash
npm install
```

## 3. Start the website
In terminal 1:

```bash
npm run dev
```

Open the local address printed by Vite (normally http://localhost:5173).

## 4. Start the AI server
Open a second terminal in the same folder:

```bash
npm run server
```

The AI server runs at http://localhost:3001.

## 5. Connect Gemini AI
1. Create an API key in Google AI Studio: https://aistudio.google.com/app/apikey
2. Copy `.env.example` to a new file named `.env`.
3. Put your key after `GEMINI_API_KEY=`.
4. Save the file and restart `npm run server`.

The key is read only by the local server. Do not paste it into React files or share it publicly. See the official Gemini API documentation: https://ai.google.dev/gemini-api/docs/get-started

## Demo logins
- Student: `student@btechhub.demo` / `Student123!`
- Faculty: `faculty@btechhub.demo` / `Faculty123!`
- Admin: `admin@btechhub.demo` / `Admin123!`

You can also create new student or faculty accounts from the sign-up screen.

## Test checklist
1. Sign in as faculty.
2. Open Faculty Workspace → Upload resource. Add a title and optional small PDF.
3. Publish a notice from Faculty Workspace → Publish notice.
4. Log out and sign in as student.
5. Open Study Library and Notices to see the new content.
6. Open AI Study Tutor and ask a question after connecting the Gemini key.
7. Sign in as admin to see the account/content overview.

## Important prototype limitations
This is a local browser prototype, not yet a production multi-user service:
- Accounts, materials and notices are stored in the current browser's localStorage. Other users/devices will not see the same data.
- Passwords are not securely hashed in this demo. Do not use real passwords or real personal data.
- Faculty self-registration is open for testing. A real public portal must verify faculty accounts.
- Local uploads are stored in browser storage and limited to 2 MB. Production needs Firebase Storage or another managed storage service.
- The admin screen is an overview, not a full user-management system.
- Before public deployment, add Firebase Authentication, Firestore, Storage, security rules, server-side role verification, rate limits, moderation and privacy terms.

## Next development phase
Move the prototype to Firebase so students and faculty can use the same accounts and shared content from different devices. Add institution verification, course/subject mapping, question-bank management and AI grounding from faculty-approved materials.
