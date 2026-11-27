KodeMamas Website

Code in Your Language. Learn Anywhere. Build Your Future.

The KodeMamas website is a full-stack web project designed to introduce and showcase an inclusive technology education initiative in South Africa.

The platform focuses on reducing barriers to programming education through multilingual learning, accessible technology and community-centred digital inclusion.

Project Overview

The website provides information about the KodeMamas learning platform, its mission, educational approach and technology.

It also includes interactive features that demonstrate how learners, mentors and potential partners could engage with the project.

Features

- Landing page: Introduces the KodeMamas mission, product and educational approach.
- Multilingual learning showcase: Displays supported and planned language options.
- AI coding tutor: Interactive coding-question interface connected to a Gemini API backend, with predefined fallback responses.
- Contact form: Accepts partnership, mentorship and general enquiries.
- Content management interface: Demonstrates editing website content and statistics.
- Impact dashboard: Displays project metrics using demonstration data.
- News section: Presents educational and project-related articles.
- Responsive interface: Designed for different screen sizes.
- SEO metadata: Includes page descriptions and social-sharing metadata.

Technology Stack

Technology| Purpose
React 19| User interface
TypeScript| Application development
Vite| Development server and build tooling
Tailwind CSS| Styling and responsive layouts
Express.js| Backend server and API routes
Google Gemini API| AI tutor integration
Lucide React| Icons
Motion| Animation library
Node.js| Server runtime

Project Architecture

The application follows a frontend-and-backend structure.

Kodemamas-website-/
│
├── src/
│   ├── components/
│   │   ├── Header
│   │   ├── Hero
│   │   ├── About
│   │   ├── Contact
│   │   ├── CMSAdmin
│   │   ├── AITutorPlayground
│   │   ├── Languages
│   │   └── ...
│   │
│   ├── App.tsx
│   ├── main.tsx
│   ├── index.css
│   └── types.ts
│
├── server.ts
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── .gitignore

Getting Started

Requirements

- Node.js and npm
- Git
- A code editor such as Visual Studio Code

1. Clone the repository

git clone https://github.com/april07-pi/Kodemamas-website-.git

2. Open the project

cd Kodemamas-website-

3. Install dependencies

npm install

4. Configure the Gemini API

Create a local ".env" file in the project root:

GEMINI_API_KEY=your_gemini_api_key

Keep API credentials private. Never commit your ".env" file or expose API keys in frontend code.

The AI tutor has predefined fallback responses when a Gemini API key is unavailable.

5. Run the development server

npm run dev

The Express development server is configured to use port "3000".

6. Build the application

npm run build

7. Start the production server

After a successful build:

npm start

Backend API Routes

The Express server currently provides these routes:

Method| Endpoint| Purpose
GET| "/api/cms/content"| Retrieve website content
POST| "/api/cms/content"| Update website content
GET| "/api/cms/submissions"| Retrieve contact enquiries
POST| "/api/contact"| Submit a contact enquiry
POST| "/api/chat"| Send a question to the coding tutor

Development note: CMS content and enquiries currently use in-memory storage. Persistent database storage and appropriate authentication are future improvements.

Project Goals

KodeMamas aims to:

- Make programming education more accessible.
- Encourage women and girls to explore technology careers.
- Introduce coding through familiar South African contexts.
- Promote multilingual digital education.
- Connect learners with mentors and potential partners.
- Support digital inclusion in underserved communities.

Future Improvements

- Add secure authentication and role-based CMS access.
- Integrate persistent database storage.
- Implement reliable email delivery for contact enquiries.
- Improve AI tutor error handling and search-source verification.
- Add automated testing.
- Improve accessibility and mobile performance.
- Add real, verified project impact statistics.
- Expand multilingual educational content.

Developer

Nokwazi Nobuhle Xaba

Student developer and creator of KodeMamas.

GitHub: https://github.com/april07-pi

Project

Repository: https://github.com/april07-pi/Kodemamas-website-

---

KodeMamas — Code in Your Language. Learn Anywhere. Build Your Future.
