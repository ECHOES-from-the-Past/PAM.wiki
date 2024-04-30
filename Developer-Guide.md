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

# Abstraction

# Class diagram
- The components are abstracted using OOP principles. All elements follow the template on the left, as shown below:

[![](https://mermaid.ink/img/pako:eNqVVG1r2zAQ_itGUEiKE-I4bhMTClmyD4O1dLSwMfzlIiuNqCx5kgzN2uy37-y8WOrSbjM2tu4e3z16TnfPhKqckZRQAcYsODxoKDIZ4JVzzajlSgb3H3aWBhNYVpQCLAued9b6Ams1X1Zo7AV2U7LWo8o6BIjZEfHraGtRq0o2qTqgH6qCSdsx3e7Ovc2km32-Bmnd1Csu2C3YtW-5gcIhUTA-V9JiXM92C9qwfO9B5t-uPy8UbfIHLVAqCzW3e29fkiFuropSSYQbJy7q6a_mTFvg0m5884IZqnkjReuw3Arnd6MqTVnmAKiSxuqKWqU77bbCowzdFlrW27v--Gml9I3PtvNa252qGYkyEpz3evVXv3-Oi7uNELA8UNqV4GBzq8Bzh_Te_1Xp_C-CHQkcY77DoY3n86jtb3Gx7MmpeakMb_X-p-S-cm563-MSmE5hiUUCaq-u3qDFhT3ZCEpLqM8fiJPuNX9YC3xsB-stwgCzqEfm1NyUyr4LqGQb43SH-fu6--LurJReXynqiGtYiUcR9MaJW79e6TR9QXn_yJEGWCgmc3Pgcna2A-GBP_yJ5ziY_ai4BcnhHcozjzIGEoo2HRzgbdcsMFRp5nQ4-v-T8ewVYxKSgukCeI6jtEmeEcyEWpEUP3PQjxnJ5BZxUFl1t5GUpNjGLCRVmeMw3U9ekq5AGLSWIL8r5a1J-kyeSBqNo_7wchRPLiaTSTSIoyQkG5L2LpL-OEniZBzH8SiJBsNtSH42IaJ-FMXDy2QwGVyMR5eTURQSlnOcINf72V-_tr8BjILaSg?type=png)](https://mermaid.live/edit#pako:eNqVVG1r2zAQ_itGUEiKE-I4bhMTClmyD4O1dLSwMfzlIiuNqCx5kgzN2uy37-y8WOrSbjM2tu4e3z16TnfPhKqckZRQAcYsODxoKDIZ4JVzzajlSgb3H3aWBhNYVpQCLAued9b6Ams1X1Zo7AV2U7LWo8o6BIjZEfHraGtRq0o2qTqgH6qCSdsx3e7Ovc2km32-Bmnd1Csu2C3YtW-5gcIhUTA-V9JiXM92C9qwfO9B5t-uPy8UbfIHLVAqCzW3e29fkiFuropSSYQbJy7q6a_mTFvg0m5884IZqnkjReuw3Arnd6MqTVnmAKiSxuqKWqU77bbCowzdFlrW27v--Gml9I3PtvNa252qGYkyEpz3evVXv3-Oi7uNELA8UNqV4GBzq8Bzh_Te_1Xp_C-CHQkcY77DoY3n86jtb3Gx7MmpeakMb_X-p-S-cm563-MSmE5hiUUCaq-u3qDFhT3ZCEpLqM8fiJPuNX9YC3xsB-stwgCzqEfm1NyUyr4LqGQb43SH-fu6--LurJReXynqiGtYiUcR9MaJW79e6TR9QXn_yJEGWCgmc3Pgcna2A-GBP_yJ5ziY_ai4BcnhHcozjzIGEoo2HRzgbdcsMFRp5nQ4-v-T8ewVYxKSgukCeI6jtEmeEcyEWpEUP3PQjxnJ5BZxUFl1t5GUpNjGLCRVmeMw3U9ekq5AGLSWIL8r5a1J-kyeSBqNo_7wchRPLiaTSTSIoyQkG5L2LpL-OEniZBzH8SiJBsNtSH42IaJ-FMXDy2QwGVyMR5eTURQSlnOcINf72V-_tr8BjILaSg)


# Explanation
- In an .mei file, the structure of a neume and syllable are as follows:
```xml
<!-- Example of an Aquitanian chant -->
<score>
  <scoreDef xml:id="...">
    <staffGrp xml:id="...">
      <staffDef n="1" lines="1" notationtype="neume" xml:id="...">
    </staffGrp>
  </scoreDef>

  <syllable xml:id="...">
    <syl wordpos="i" con="d" xml:id="...">pa</syl>
    <neume xml:id="...">
      <nc loc="1" xml:id="..."/>
      <nc loc="1" xml:id="..."/>
      <nc loc="2" tilt="ne" xml:id="..."/>
    </neume>
    <neume xml:id="...">
      <nc loc="4" xml:id="..."/>
      <nc loc="4" xml:id="..."/>
      <nc loc="5" tilt="ne" xml:id="..."/>
      <nc loc="2" xml:id="..."/>
    </neume>
  </syllable>
  <!-- more <syllable> elements -->
</score>
```
- From the structure above, we can "encapsulate" the neume and syllable into classes, following OOP principles. The classes are as follows:
  - `Syllable` for the `<syllable>` element, which contains:
    - `syl` for the `<syl>` element
    - NeumeComponent for all the `<nc>` elements. Due to two different notation types, we have 2 classes (below). Each class contains different attributes and methods, while both inherit same attributes such as `xml:id` and `tilt`, and methods such as `highlight()`.
      - `NeumeComponentAQ` for the Aquitanian notation
      - `NeumeComponentSQ` for the Square notation
