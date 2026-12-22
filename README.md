# Adel Expressive Profile

A GitHub Profile README generator built with **Material 3 Expressive**. Customize your profile header, about section, tech stack, projects, activity stats, social links, colors, and themes, then preview and download the generated README.

This project is a modified version of [Expressive Profile](https://github.com/metawka/expressive-profile) by **metawka**. The original copyright notice and MIT License are retained.

## Features

- Load a GitHub profile by username.
- Customize the header, about section, technologies, projects, activity stats, and social links.
- Switch between light and dark themes and customize colors and visual styles.
- Preview the generated profile README live.
- Download the result as a ZIP archive.
- Install the generated files directly to GitHub.

## Run locally

Make sure [Node.js](https://nodejs.org/) and npm are installed. Then run:

```bash
npm install
npm run dev
```

Open the local URL shown in the terminal (the Vite development server uses port `5230` in this project).

## Build for production

```bash
npm run build
```

The production build is generated in the `dist/` folder.

## Language

The application interface and project documentation are English-only.

## Credits and license

The original project was created by [metawka](https://github.com/metawka): [Expressive Profile](https://github.com/metawka/expressive-profile).

This modified project retains the original copyright notice and **MIT License** terms. See [LICENSE](./LICENSE) for the full license.

## Note

Some GitHub integrations, including the authentication service and workflow action, still rely on services and code from the original project. Rebranding this interface does not transfer ownership of those services.
