## About this repo
- This project is a wiki documentation for a minecraft server, made for users to navigate easily through the available documentation as a static page to minimize loading times.
- Documentation must be handled using `.md` or `.mdx` format
- There is no `.env` file as it is not necessary

## About technologies
- This project runs nodejs 22 or higher, uses typescript to develop faster javascript
- The framework used is Astro with TailwindCSS, so if you must add styling please use tailwind as long as you can. if you are unable to implement a styling feature because of limitations of tailwind, then you can proceed with vanilla css as a `<Style>` object.

## Dev environment tips
- This project uses `bun` to run, DO NOT USE `npm`, `npx`, `yarn` or `pnpm`
- If `bun` is not installed, prompt the user to install it using the following URL: `https://bun.com/docs/installation`
- To start the project in development mode use `bun run dev`
- To start creating documentation tell the user to start by looking the folder located on `src/content/docs`
- The format of the documentation must be the following:
    ```mdx
    ---
    title: {rendered title} // example: This is the title of the demo page
    description: {rendered description} // example: This is the description of the demo page
    section: {name of the section that belongs to} // example: Start
    order: {its place on the section list as a number from 1 to N} // example: 1
    ---

    {body} // the body of the file containing everything else in md - mdx language

    ```

## Project structure
The project structure may vary through the development, keep track of them files in this section to streamline process for your future self.

.
├── AGENTS.md
├── README.md
├── astro.config.mjs
├── bun.lock
├── package.json
├── public
│   ├── favicon.ico
│   └── favicon.svg
├── src
│   ├── components
│   │   ├── next-steps.astro
│   │   ├── pagination.astro
│   │   ├── sidebar.astro
│   │   ├── table-of-contents.astro
│   │   └── topbar.astro
│   ├── content
│   │   └── docs
│   │       ├── getting-started
│   │       │   ├── index.mdx
│   │       │   └── test2.mdx
│   │       └── test
│   │           └── test.mdx
│   ├── content.config.ts
│   ├── layouts
│   │   └── layout.astro
│   ├── lib
│   │   └── index.ts
│   ├── pages
│   │   ├── docs
│   │   │   └── [...slug].astro
│   │   └── index.astro
│   └── styles
│       └── global.css
└── tsconfig.json