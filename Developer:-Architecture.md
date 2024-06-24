# Architecture
The application is primarily client-side rendering, i.e., without having a backend. It uses [localStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) to save search options (query, checkboxes, etc.).

Starting from version 0.4.0, the new architecture is introduced that can be visualized with the graph below. The main stages for the backend/server-side rendering are:
1. Use GitHub API to retrieve a list of files from [GABCtoMEI](https://github.com/ECHOES-from-the-Past/GABCtoMEI) repository
2. Process XML document into JSON, and to use and to analyse the JSON data to obtain metadata and other characteristics of the chant
3. Save all of the information as `Chant` object to `database.json` file
4. Put the `database.json` file into the web application build folder and treat is as an "API endpoint", accessible via ["./database.json"](https://echoes-from-the-past.github.io/mei-analyser/database.json)

When a search is performed (user clicks on "Search" button), the interface will communicate with this endpoint to retrieve the chants and process them on the client side.

![Architecture of mei-analyser as of version 0.4.0](https://github.com/ECHOES-from-the-Past/mei-analyser/assets/24505220/77943477-1236-4824-8ffd-566d8d87263f)
