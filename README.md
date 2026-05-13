<div align="center">

# Azency.ai

**A modern agency landing page** — services, portfolio, team, and contact in one fast, responsive experience.

[![Live site](https://img.shields.io/badge/Live%20site-azencyai.netlify.app-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://azencyai.netlify.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/Rajeebdas/AzencyAi)

</div>

---

## Live demo

**[https://azencyai.netlify.app/](https://azencyai.netlify.app/)**

Open the link above to explore the full site — light/dark theme, smooth motion, and a polished layout built for a creative agency brand.

---

## Highlights

- **Hero & narrative** — Strong first impression with clear positioning
- **Trusted-by strip** — Logo cloud for social proof
- **Services** — Card-based layout for offerings
- **Our work** — Project showcase with imagery
- **Team** — People and roles
- **Contact** — Get-in-touch section with feedback via toast notifications
- **Theme toggle** — Light and dark mode with preference remembered in the browser
- **Custom cursor** — Subtle interactive cursor on desktop
- **Responsive** — Mobile-friendly navigation and sections

---

## Tech stack

| Layer | Choice |
|--------|--------|
| UI | [React](https://react.dev/) 19 |
| Build | [Vite](https://vite.dev/) 8 |
| Styling | [Tailwind CSS](https://tailwindcss.com/) 4 + [@tailwindcss/vite](https://tailwindcss.com/docs/installation/using-vite) |
| Motion | [Motion](https://motion.dev/) |
| Feedback | [react-hot-toast](https://github.com/timolins/react-hot-toast) |

---

## Getting started

```bash
# Install dependencies
npm install

# Local dev server (with HMR)
npm run dev

# Production build
npm run build

# Preview production build locally
npm run preview
```

Then open the URL Vite prints in the terminal (usually `http://localhost:5173`).

---

## Deploy

The repo includes a [`netlify.toml`](./netlify.toml) preset:

- **Build command:** `npm run build`
- **Publish directory:** `dist`

Connect the GitHub repository to [Netlify](https://www.netlify.com/) and deploy from the `main` branch, or push to your connected repo to trigger automatic deploys.

---

## Project structure (overview)

```
src/
├── App.jsx              # Layout, theme, cursor
├── components/          # Navbar, Hero, Services, OurWork, etc.
├── assets/              # Images & icons
└── index.css            # Global styles
```

---

## License

This project is private (`"private": true` in `package.json`). Adjust licensing here if you open-source the repository.
