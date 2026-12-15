# Ziyad Benhocine

Computer science student at Université Paris Dauphine-PSL. I like taking an idea all the way to a working product: designing it, building the full stack and shipping it, often using AI as part of the product itself.

## Projects

### Pi Lab *(in development)*
**Co-founder** — AI-powered math practice web app, from middle school to master's level.

Students import their own course material (PDFs, photos) and get practice tailored to what they are actually studying.
- AI-generated exercises with progressive hints and step-by-step corrections
- Revision tools built from the student's own courses: summaries, flashcards, mock exams
- Personal tutor mode that explains concepts and answers questions
- Gamification to keep students practicing every day
- Technical: PDF and photo course parsing, LaTeX math rendering, row-level security in PostgreSQL, automatic secret scanning before every commit and push

`Next.js` `React` `TypeScript` `Tailwind CSS` `Supabase / PostgreSQL` `Python` `KaTeX` `Generative AI` — *private code*

### Insider SaaS Platform *(in development)*
**Project lead** — Web platform for Insider Coaching, a financial markets mentoring company.

One application bringing together program sales, the student area and the team's management space.
- Architecture and full-stack development
- Passwordless authentication, role-based access control and database security policies
- Automated tests, protected branches and review workflow before each release
- Technical: one-time code sign-in, versioned database migrations, continuous integration with GitHub Actions

`Next.js` `TypeScript` `Supabase / PostgreSQL` `Vercel` `GitHub Actions` — *private code*

### Insider Coaching — Automations
**In charge of internal automations** for the same company.
- AI-scheduled tasks that run day-to-day operations (client follow-up, reminders, daily reports)
- No-code automation workflows connecting the company's tools
- Discord bot for the student community (roles, moderation, success stories)

`Generative AI APIs` `Make` `Discord API` `Python` — *private code*

### [Content-Based Medical Image Retrieval (CBIR)](https://github.com/ziyad-benhocine/cbir-imagerie-medicale)
Search engine for radiology images: give it an X-ray, CT or MRI image and it finds the most similar ones in a medical dataset.
- Image similarity combining color histograms, texture, shape (Hu moments) and brightness, with adjustable weights
- Filters by exam type and body region, and Pinterest-style incremental search
- Desktop interface, precomputed feature index and unit tests
- Comparative study of RGB vs HSV color spaces

`Python` `OpenCV` `NumPy` `pandas` `CustomTkinter` `pytest`

## Contact
- Email: ziyad.benhocine@dauphine.eu
