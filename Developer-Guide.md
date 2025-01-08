# TOC
On this page:
- [`Local development`](#local-development)
- [`npm` scripts](#npm-scripts)
- [`Dependencies & documentation`](#dependencies--documentation)
- [`Architecture`](#architecture)
- [`Abstraction: Class diagram`](#abstraction--class-diagram)

# Local Development
- Prerequisite knowledge: HTML, JavaScript, git, GitHub
- Prerequisite packages: `git`, `nodejs`, `npm` (or `deno` (v2), `bun`, `yarn`) 
- Clone the repository and change directory to the folder
```bash
git clone https://github.com/ECHOES-from-the-Past/mei-analyser.git
cd mei-analyser
```
- Install dependencies
```bash
npm i
```

- Update the local "database" to retrive interested MEI files from `GABCtoMEI`
```
npm run database
```

- Run local development website as follow. By default, the local development website should be available at address **`http://localhost:5173`**
```bash
npm run dev
```

- Edit the source code using any text/code editor of choice. Once the file is saved and the localhost development website is still up, the page will automatically be reloaded with the changes (thanks to Vite).

# `npm` scripts
- `npm run dev` - Start development server at **`http://localhost:5173`**
- `npm run database`: runs the `src/database/database.mjs` to update the list of MEI files in the `src/database/database.json` (*git ignored!*)
- `npm run build` - Production build, including processing the "database" with `NODE_ENV=production`
- `npm run preview` - Serve the production build with root path `/mei-analyser/`, similar to the GitHub Pages page path

# Dependencies & documentation
- [Vite](https://vitejs.dev/) for development and build - MIT License
- [Verovio](https://www.verovio.org/) for MEI rendering - LGPL 3.0 License
- [Octokit](https://github.com/octokit/core.js) to obtain MEI files' content from `GABCtoMEI` - MIT license
- [Svelte](https://svelte.dev) for web components design.
- [TailwindCSS](https://tailwindcss.com) for styling class & [bits-ui](https://bits-ui.com/docs/introduction) for styling components - both under MIT license
- [node-xml2js](https://github.com/Leonidas-from-XIV/node-xml2js) to parse XML to JSON on the backend/database

# Abstraction: Class diagram
- The components extracted from the MEI files are abstracted using OOP principles.

[![](https://mermaid.ink/img/pako:eNqVVG1r2zAQ_itGUEiKE-I4bhMTClmyD4O1dLSwMfzlIiuNqCx5kgzN2uy37-y8WOrSbjM2tu4e3z16TnfPhKqckZRQAcYsODxoKDIZ4JVzzajlSgb3H3aWBhNYVpQCLAued9b6Ams1X1Zo7AV2U7LWo8o6BIjZEfHraGtRq0o2qTqgH6qCSdsx3e7Ovc2km32-Bmnd1Csu2C3YtW-5gcIhUTA-V9JiXM92C9qwfO9B5t-uPy8UbfIHLVAqCzW3e29fkiFuropSSYQbJy7q6a_mTFvg0m5884IZqnkjReuw3Arnd6MqTVnmAKiSxuqKWqU77bbCowzdFlrW27v--Gml9I3PtvNa252qGYkyEpz3evVXv3-Oi7uNELA8UNqV4GBzq8Bzh_Te_1Xp_C-CHQkcY77DoY3n86jtb3Gx7MmpeakMb_X-p-S-cm563-MSmE5hiUUCaq-u3qDFhT3ZCEpLqM8fiJPuNX9YC3xsB-stwgCzqEfm1NyUyr4LqGQb43SH-fu6--LurJReXynqiGtYiUcR9MaJW79e6TR9QXn_yJEGWCgmc3Pgcna2A-GBP_yJ5ziY_ai4BcnhHcozjzIGEoo2HRzgbdcsMFRp5nQ4-v-T8ewVYxKSgukCeI6jtEmeEcyEWpEUP3PQjxnJ5BZxUFl1t5GUpNjGLCRVmeMw3U9ekq5AGLSWIL8r5a1J-kyeSBqNo_7wchRPLiaTSTSIoyQkG5L2LpL-OEniZBzH8SiJBsNtSH42IaJ-FMXDy2QwGVyMR5eTURQSlnOcINf72V-_tr8BjILaSg?type=png)](https://mermaid.live/edit#pako:eNqVVG1r2zAQ_itGUEiKE-I4bhMTClmyD4O1dLSwMfzlIiuNqCx5kgzN2uy37-y8WOrSbjM2tu4e3z16TnfPhKqckZRQAcYsODxoKDIZ4JVzzajlSgb3H3aWBhNYVpQCLAued9b6Ams1X1Zo7AV2U7LWo8o6BIjZEfHraGtRq0o2qTqgH6qCSdsx3e7Ovc2km32-Bmnd1Csu2C3YtW-5gcIhUTA-V9JiXM92C9qwfO9B5t-uPy8UbfIHLVAqCzW3e29fkiFuropSSYQbJy7q6a_mTFvg0m5884IZqnkjReuw3Arnd6MqTVnmAKiSxuqKWqU77bbCowzdFlrW27v--Gml9I3PtvNa252qGYkyEpz3evVXv3-Oi7uNELA8UNqV4GBzq8Bzh_Te_1Xp_C-CHQkcY77DoY3n86jtb3Gx7MmpeakMb_X-p-S-cm563-MSmE5hiUUCaq-u3qDFhT3ZCEpLqM8fiJPuNX9YC3xsB-stwgCzqEfm1NyUyr4LqGQb43SH-fu6--LurJReXynqiGtYiUcR9MaJW79e6TR9QXn_yJEGWCgmc3Pgcna2A-GBP_yJ5ziY_ai4BcnhHcozjzIGEoo2HRzgbdcsMFRp5nQ4-v-T8ewVYxKSgukCeI6jtEmeEcyEWpEUP3PQjxnJ5BZxUFl1t5GUpNjGLCRVmeMw3U9ekq5AGLSWIL8r5a1J-kyeSBqNo_7wchRPLiaTSTSIoyQkG5L2LpL-OEniZBzH8SiJBsNtSH42IaJ-FMXDy2QwGVyMR5eTURQSlnOcINf72V-_tr8BjILaSg)

# Architecture
On the client side, the application uses [localStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) to save search options (query, checkboxes, etc.).

Starting from version 0.4.0, the new architecture is introduced with a backend process and a JSON file as database. It is visualized in the graph below. The main stages for the backend/server-side rendering are:
1. Use GitHub API to retrieve a list of files from [GABCtoMEI](https://github.com/ECHOES-from-the-Past/GABCtoMEI) repository
2. Process XML document into JSON, and to use and to analyse the JSON data to obtain metadata and other characteristics of the chant
3. Save all of the information as `Chant` object to `database.json` file
4. Put the `database.json` file into the web application build folder and treat is as an "API endpoint", accessible via ["./database.json"](https://echoes-from-the-past.github.io/mei-analyser/database.json)

When a search is performed (user clicks on "Search" button), the interface will communicate with this endpoint to retrieve the chants and process them on the client side.

![Architecture of mei-analyser as of version 0.4.0](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/77943477-1236-4824-8ffd-566d8d87263f)

