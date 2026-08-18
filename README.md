# Xun Lei — Personal Portfolio

A responsive personal portfolio built with Svelte and Vite. The site presents my
data science projects, experience, education, publication, résumé, and contact
information in a single-page layout.

**Live site:** [xunlei.im](https://xunlei.im)

## Highlights

- Responsive project gallery with category filters
- Expandable project summaries and links
- Embedded Tableau dashboard preview
- Automatic light/dark theme with a manual toggle
- Experience, education, achievement, publication, and résumé sections
- Custom privacy and 404 pages

## Featured Projects

- [Real-Time Transit RAG System](https://github.com/xunlei7/TransitGuard) —
  answers NYC subway status and arrival questions using freshness-validated
  MTA GTFS-Realtime evidence, with explicit abstention when evidence is stale
  or incomplete.
- [SnapStyle — Smart Wardrobe Assistant](https://github.com/CJ-TA-ORG/dsan-6700-f25-final-project-group-5)
- [Reddit Big Data Analysis](https://github.com/gu-dsan6000/fall-2025-project-team11)
- [D.C. Green Space Equity](https://github.com/xunlei7/dc-green-space-equity)
- [Cybersecurity Digital Literacy](https://github.com/xunlei7/Cybersecurity-Digital-Literacy)
- Additional machine learning, NLP, data visualization, and Tableau projects
  are available on the live site.

## Tech Stack

- [Svelte](https://svelte.dev/)
- [Vite](https://vite.dev/)
- JavaScript, HTML, and CSS
- Tableau Public
- AWS EC2 and Nginx

## Project Structure

```text
.
├── README.md
└── xunlei_app/
    ├── public/              # Images, résumé, and other static assets
    ├── src/
    │   ├── components/      # Shared Svelte components
    │   ├── data/            # Portfolio data
    │   ├── routes/          # Home, privacy, and 404 views
    │   ├── stores/          # Theme state
    │   ├── App.svelte
    │   └── main.js
    ├── index.html
    ├── package.json
    └── vite.config.js
```

## Local Development

Requirements: Node.js 18 or newer and npm.

```bash
cd xunlei_app
npm install
npm run dev
```

Open the local URL shown by Vite, normally
[http://localhost:5173](http://localhost:5173).

## Production Build

```bash
cd xunlei_app
npm run build
npm run preview
```

The production output is generated in `xunlei_app/dist/`.

## Updating Portfolio Content

The main portfolio layout and featured project cards are defined in
`xunlei_app/src/routes/Home.svelte`. Static project images belong in
`xunlei_app/public/`.

Some legacy project metadata is stored in `xunlei_app/src/data/data.js` and
mapped into the project gallery by `Home.svelte`.

## Author

**Xun Lei (雷迅)**

- [GitHub](https://github.com/xunlei7)
- [LinkedIn](https://www.linkedin.com/in/xun-lei-2485aa283)
- [Portfolio](https://xunlei.im)
- Email: [tonylei233@gmail.com](mailto:tonylei233@gmail.com)

## License

This is a personal portfolio project. All rights reserved.
