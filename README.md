# Ibrahim Saleh | Portfolio

Personal portfolio site for Ibrahim Saleh, Frontend Developer (Angular and ASP.NET Core). It shows featured projects, pulls live repositories from GitHub, and has an animated 3D hero section.

Live site: https://portfolio-g-9195.vercel.app

## Features

- Animated 3D hero scene built with Three.js
- Featured projects section with tech tags, live links and GitHub links
- Live GitHub projects list loaded from the GitHub API
- Custom cursor, scroll reveal animations and a responsive navbar
- Contact section with links to GitHub, LinkedIn, Mostaql and Khamsat
- Responsive layout for mobile, tablet and desktop

## Tech Stack

- TypeScript
- Vite
- Three.js
- SCSS

## Getting Started

```bash
git clone https://github.com/IbrahimS369/Portfolio.git
cd Portfolio
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## Project Structure

```
src/
  components/   hero, navbar, projects, contact, cursor, reveal
  data/         profile details and the projects list
  services/     GitHub API calls
  styles/       SCSS files
  three/        3D hero scene
```

To add or edit a project, change `src/data/projects.ts`.

## Contact

- GitHub: https://github.com/IbrahimS369
- LinkedIn: https://www.linkedin.com/in/ibrahim-salehh
- Email: ibrahim.saleh366@gmail.com
