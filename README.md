# Youana Beshay | Personal Portfolio

My personal portfolio website, built with [Astro](https://astro.build/) and hosted on GitHub Pages. It brings my projects, skills, and interests together in one place, so employers, recruiters, and other developers can quickly see what I build and how to reach me.

**Live website:** https://youanab.github.io/

## About This Project

I created this website for the Portfolio Project in my Job Preparation course at John Abbott College. My goal was to present my work professionally while keeping a design that feels like me, with a rose and burgundy palette, pinned notes, and a polaroid-style introduction.

## Website Sections

- **Home:** a short introduction with a typing animation and an interactive polaroid.
- **About Me:** my background, IT support experience, and interest in development and cybersecurity.
- **Featured Projects:** three projects with screenshots, descriptions, and links to the code.
- **Skills:** programming languages, frameworks, IT and cybersecurity tools, and professional skills.
- **Beyond Coding:** my hobbies and community volunteering.
- **Contact:** links to my email, LinkedIn, and GitHub.

## Featured Projects

| Project               | Description                                                                                            | Technologies                  | Links                                                                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Crazy Eights Game** | A console version of the classic card game with an optional computer opponent, scoring, and save/load. | C#, .NET 8                    | [Code](https://github.com/YouanaB/CrazyEightsGame)                                                                             |
| **My Disney World**   | An interactive Disney-themed website that uses character data from the Disney API.                     | HTML, CSS, JavaScript         | [Live site](https://youanab.github.io/Web-1-Final-Project-2025/) · [Code](https://github.com/YouanaB/Web-1-Final-Project-2025) |
| **Meal Mate**         | A recipe organizer that helps students save, search, filter, and sort meal ideas.                      | Kotlin, Compose Multiplatform | [Code](https://github.com/YouanaB/App-Dev-II-Assignment-3)                                                                     |

## Design and Features

- Responsive layout for desktop, tablet, and phone.
- Navigation bar that stays visible while scrolling on larger screens.
- Smooth scrolling between sections.
- Polaroid movement that turns off for visitors who prefer reduced motion.
- Reusable project, skill, and interest cards generated from data in the Astro page.

## Built With

- **Astro:** static site generator
- **HTML and CSS:** structure, styling, and responsive design
- **JavaScript / TypeScript:** navigation and animations
- **GitHub Actions:** automatic build and deployment
- **GitHub Pages:** hosting

## Project Structure

```text
/
├── .github/workflows/
│   └── deploy.yml          # Builds and deploys the website
├── public/
│   ├── icons/              # Website icons
│   └── images/             # Illustration and project screenshots
├── src/
│   ├── pages/
│   │   └── index.astro     # Page content and scripts
│   └── styles/
│       └── global.css      # Styling and responsive layouts
├── astro.config.mjs
├── package.json
└── README.md
```

## Deployment

Every push to the `main` branch starts a GitHub Actions workflow that builds the website and publishes it to GitHub Pages.
