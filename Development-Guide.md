# Local Development
- Prerequisite knowledge: HTML, JavaScript, git, GitHub
- Prerequisite packages: `git`, `npm` (or any alternatives such as `pnpm`, `deno`, `bun`) 
- Clone the repository and change directory to the folder
```bash
git clone --recurse-submodules https://github.com/ECHOES-from-the-Past/mei-analyser.git
cd mei-analyser
```

- Install dependencies
```bash
npm i
```

- Run local development website as follow. By default, the local development website should be available at address **`http://localhost:5173`**
```bash
npm run dev
```

- Edit the source code using any text/code editor of choice. Once the file is saved and assume the localhost development website is still up, the page will automatically be reloaded with the changes (thanks to Vite).

- To properly contribute to the project, see *Contributing to the project* below.

# Contributing to the project
- To contribute to the project, please either:
  - Create a branch from the `main` branch of the project. The branch name should tell the feature that you're implementing.
  ```bash
  git checkout -b <feature-name>
  ## for example
  git checkout -b highlight-oricus-neume
  ```
  - Fork the project to your personal repository
- Add changes, commit the changes with detailed messages, and push the changes on to your branch.
```bash
git add file.js # or `git add -A` to add all changes
git commit -m "Adjusted feature A to do something"
git push
```
- Make sure to test the feature thoroughly. If a bug occurs that is not because of your implementation, submit an issue and details on how to recreate the bug!
- Once changes are complete, create a **Pull Request** and set [notkaramel](https://github.com/notkaramel) as the reviewer.

# `Vite`-specific notes
- To detect `development` or `production` environment, use `import.meta.env.MODE` from Vite (see [Vite documentation](https://vitejs.dev/guide/env-and-mode#modes)). This is important due to the root file path to the MEI files (called "database") is different in development and production environment.
```js
const env = import.meta.env.MODE
console.log(env) // `development` or `production`

// proceed with an if statement
```

# `npm` scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production, including documentation and database (MEI files)
- `npm run preview` - Serve the production build with root path `/mei-analyser/`, similar to the GitHub Pages path
- `npm run database` - make a copy of the database (MEI files) inside the `./dist/database/` folder. This is called within the `build` script, but can be called separately.
- `npm run docs` - make the folder `./dist/docs/` and generate documentation using [JSdoc](https://jsdoc.app/)
- `npm run updateDatabaseList`: update the list of MEI files in the `./src/search/database.json`. This is only necessary when the submodule `GABCtoMEI` is resynced.
- `npm test` - Run the algorithm test file(s) 

# Package dependencies
- [Vite](https://vitejs.dev/) for development and build - MIT License
- [Verovio](https://www.verovio.org/) for MEI rendering - LGPL 3.0 License
  - Note that **`Verovio`** is injected directly to the webpage instead of being imported to the script. This is because the [Verovio package on `npm`](https://www.npmjs.com/package/verovio) is a stable version, with limitation to rendering MEI chants; hence, we use the _development_ version.

# Code Style
- Variable naming: camelCase
- Class naming: PascalCase
- Method naming: camelCase
- Constants: UPPERCASE
- File naming: kebab-case
- Note: the code style was determined later on in the project; hence, some functions/variable names may not be updated (yet) to follow the style.

# Terminologies in the MEI analyser
- **MEI file path**: usually the location and the name of the file, ends with `.mei` extension.
- **MEI Content**: the content of the MEI file, parsed DOMParser in text/xml mode.
