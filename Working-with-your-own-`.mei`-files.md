> For Francesco

1. Go to `src/database/database.mjs`

2. Go to line 706 and 707
```js
const OWNER = 'ECHOES-from-the-Past'
const REPO = 'GABCtoMEI'
```

3. Create a repository on GitHub with your .mei files
> Let's call it `meifiles`

4. Clone it to your machine
```sh
git clone https://github.com/notkaramel/meifiles.git
```
Now you are all set up!


5. Put .mei files to that `meifiles` folder

6. Open the terminal inside the folder

7. Do the following commands
```sh
git add -A
git commit -m "Uploading MEI files" # or any other messages you like :)
git push
```

8. Go to `mei-analyser` folder and run `npm run database`

9. You should be able to see your .mei files on the interface after this

10. If you want to add/remove files from the repository, just do it and repeat step 7-8
