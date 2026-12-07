# reverie

### Your Thoughts, Your Space.

Reverie is a personal note-taking application designed to provide a calm, distraction-free space to write, organize, and manage your thoughts. It combines a minimal notebook-style interface with secure authentication, note management, and AI-powered assistance.

**Live Demo:** [Reverie](https://reverienote.vercel.app)

---

## Overview

Reverie brings the simplicity of a traditional notebook into a modern web application. Users can create and manage personal notes, write without unnecessary distractions, and use AI assistance to explore and develop their ideas.

The application focuses on a clean writing experience, intuitive interactions, and secure handling of user data.

## Features

- **Personal Notebook:** Create, edit, and delete notes in your individual workspace.
- **User Authentication:** Register, log in, and securely manage your account.
- **AI-Powered Assistance:** Interact with an AI assistant using the context of your selected note.
- **Note Management:** Search through notes and quickly access saved content.
- **Notebook-Style Editor:** A minimal writing interface designed to keep the focus on your thoughts.
- **Responsive Interface:** Designed to work across different screen sizes.
- **Ambient Experience:** Background visuals and optional ambient audio.
- **Keyboard Shortcuts:** Convenient shortcuts for common actions.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js, TypeScript |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT, HTTP-only Cookies, bcrypt |
| Security | Helmet, CORS |
| AI Integration | Groq API |

## Architecture

```text
                  ┌──────────────────────┐
                  │        User          │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │   Next.js Frontend   │
                  │                      │
                  │  Notebook Interface  │
                  │  Authentication      │
                  │  Notes Management    │
                  │  AI Chat Interface   │
                  └──────────┬───────────┘
                             │
                          REST API
                             │
                             ▼
                  ┌──────────────────────┐
                  │   Express Backend    │
                  │                      │
                  │  Authentication      │
                  │  Notes API           │
                  │  AI Chat API         │
                  └──────────┬───────────┘
                             │
                 ┌───────────┴───────────┐
                 ▼                       ▼
       ┌──────────────────┐    ┌──────────────────┐
       │   PostgreSQL     │    │     Groq API     │
       │    Database      │    │   AI Responses   │
       └──────────────────┘    └──────────────────┘
