1. Create a repository on GitHub with your .mei files.
- Let's call it `meifiles`
- The repository after creation should have a URL like **`https://github.com/yourUsername/meifiles`**

2. Clone it to your machine
```sh
git clone https://github.com/yourUsername/meifiles.git
```

3. Go to `src/database/database.mjs`

4. Go to line 9 and 10 and change the `OWNER` to your username, and the `REPO` to your repository 
```diff
- const OWNER = 'ECHOES-from-the-Past'
- const REPO = 'PAM-MEI-Database'

+ const OWNER = 'yourUsername'
+ const REPO = 'meifiles'
```
Now you are all set up!
<hr>

5. Put .mei files to that `meifiles` folder

6. Open the terminal inside the folder

7. Do the following commands
```sh
git add -A
git commit -m "Uploading MEI files" # or any other messages you like :)
git push
```

8. Go to `PAM` folder and run the following command to update your local database
```sh
npm run database
```

9. You should be able to see your `.mei` files on the interface after this

10. If you want to add/remove files from the repository, just do it and repeat step 5-8

**If you want to exclude certain files from being added to the MEI database, add to the list on line 14**
