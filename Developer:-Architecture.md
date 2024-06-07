# Architecture
The application is primarily client-side rendering, i.e., without having a backend. It uses [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) API to save search options (query, checkboxes, etc.) and the **`chantList`**, which contains all the Chant objects being parsed by the application.

As of version 0.3.0, the first "backend" endpoint was introduce as part of the CI/CD cycle using GitHub Actions. The interface will now fetch the endpoint `/database.json` to get the list of chant filenames, taken from `GABCtoMEI` project. It replaces the pre-parsed and old `src/database/database.json` file that might required to update whenever `GABCtoMEI` is updated.

![Architecture of mei-analyser as of version 0.3.0](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/943bebe2-413e-4990-b06f-6795cdebae79)

Future plans include putting the `chantList` into an endpoint similarly to `/database.json`