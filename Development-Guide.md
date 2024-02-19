# Development
- Clone the repository
```bash
# SSH clone
git clone --recurse-submodules git@github.com:ECHOES-from-the-Past/mei-analyser.git
```

# Using Vite
- To detect `development` or `production` environment, use `import.meta.env.MODE` from Vite (see [Vite documentation](https://vitejs.dev/guide/env-and-mode#modes)). This is important due to the root file path to the MEI files (called "database") is different in development and production environment.
```js
const env = import.meta.env.MODE
console.log(env) // `development` or `production`

// proceed with an if statement
```

# `npm` scripts:
- `npm run dev` - Start development server
- `npm run build` - Build for production, including documentation and database (MEI files)
- `npm run preview` - Serve the production build with root path `/mei-analyser/`, similar to the GitHub Pages path
- `npm run database` - make a copy of the database (MEI files) inside the `./dist/database/` folder. This is called within the `build` script, but can be called separately.
- `npm run docs` - make the folder `./dist/docs/` and generate documentation using [JSdoc](https://jsdoc.app/)
- `npm run updateDatabaseList`: update the list of MEI files in the `./src/search/database.json`. This is only necessary when the submodule `GABCtoMEI` is resynced.
- `npm test` - Run the algorithm test file(s) 

# Dependencies
- [Vite](https://vitejs.dev/) for development and build - MIT License
- [Verovio](https://www.verovio.org/) for MEI rendering - LGPL 3.0 License
  - Note that **`Verovio`** is injected directly to the webpage instead of being imported to the script. This is because the [Verovio package on `npm`](https://www.npmjs.com/package/verovio) is a stable version, with limitation to rendering MEI chants; hence, we use the _development_ version.