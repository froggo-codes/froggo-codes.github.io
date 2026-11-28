# Cale Childs portfolio site

One file (`index.html`) plus an `assets` folder. Every page is a view inside `index.html`:

- Home: the default
- Games: `#games`
- Media: `#media`
- About: `#about`
- Project pages: `#impasto` and `#the-last-table`

Each page is a block in the file that starts with a comment like `<!-- ============ MEDIA ============ -->`, so you can jump to the one you want to edit.

## Put it online with GitHub Pages (free)

1. On github.com, create a new public repository named `YOUR-USERNAME.github.io` (use your exact GitHub username). That name gives you the address `https://YOUR-USERNAME.github.io`.
2. Open GitHub Desktop, clone the new repo, and copy `index.html` and the `assets` folder into it.
3. Commit ("First version of portfolio") and push.
4. On GitHub, go to the repo's Settings > Pages and check that it says it's publishing from the `main` branch. The site is live within a minute or two.
5. Later, if you buy a domain such as `calechilds.com`, add it under Settings > Pages > Custom domain.

## Writing your own text

Search for the sentence you want to change and type over it. Only change the words between the tags, never the `<` `>` parts. The About page paragraphs are marked `WRITE YOUR OWN`.

## Fill in the placeholders

Search `index.html` for these and replace them:

- `REPLACE:` comments mark every image or video spot. Delete the `<div class="ph ...">` under each comment and use the `<img>` or `<video>` line in the comment instead. Put the files in `assets/` with the names shown, or change the names to match yours.
- `class="todo"` marks text and links only you can fill in (shown with a dashed purple outline). Replace the text, then delete `class="todo"` (or the word `todo`) so the outline disappears.
- `assets/resume.pdf`: add your resume PDF with this exact name. The Resume button links to it.

## Recording gameplay for the GIFs and reel

- Record a short clip of Impasto with OBS.
- Keep GIFs under about 5 MB (8 to 10 seconds, 960 px wide). A short muted MP4 also works and is smaller: use `<video src="assets/clip.mp4" autoplay muted loop playsinline></video>` in place of an `<img>`.

## Adding a new project

1. Copy one `<li class="row" ...>` block in the Games list (and in Featured games on Home if you want it there too) and update the text, tags, and `data-roles` (any of: `design`, `programming`, `writing`).
2. Copy one `<article id="view-...">` block, give it a new id like `view-jam-game`, and change its contents.
3. In the script at the bottom, add the new page to `views` (`"jam-game": "view-jam-game"`), to `navOf` (`"jam-game": "games"`), and to `titles` (`"jam-game": "Jam Game · Cale Childs"`). Then point the row's link to `#jam-game`.
