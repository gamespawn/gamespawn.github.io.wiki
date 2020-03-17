## Introduction
Each **Project** has a title, thumbnail image, team, description, email, and school year. The website generates an entry in the [Projects page](https://gamespawn.github.io/projects.html) and a separate custom page for each project.

![Projects page](https://github.com/gamespawn/gamespawn.github.io/blob/master/img/wiki/projects_1.png)

## Adding a New Project
1. Under `img/projects`, create a new folder following the naming convention: `Project_Name`.
2. In that folder, upload a thumbnail image called `thumbnail.png` or `thumbnail.jpg`. This will be the thumbnail shown in the [Projects page](https://gamespawn.github.io/projects.html) and the background of the project's custom page.
2. Under `_projects`, duplicate one of the existing `.md` files. I recommend following the file naming convention of `Project_Name.md`.
3. Modify the `.md` file to reflect the project. The top of the file consists of key-value pairs in the YAML frontmatter. Below is a description of each key:
   - title: The name of the project
   - thumbnail: The image used for the thumbnail on the [Projects page](https://gamespawn.github.io/projects.html) and the background of the project's custom page
   - team: A list of the project contributors' names.
   - email: The email of the project's primary contact or leader
   - description: A summary of the game's story, mechanics, controls, etc.
   - school-year: The year of the fall quarter in which the project was started. For example, if the project started in Winter 2021, you should put 2020.
   - download-link _(optional)_: A link to play/download the game/demo.
   - video-embed _(optional)_: The embed link to the YouTube video of the game. You can obtain an embed link by copying the video ID from the YouTube video's URL (the video ID is the random string of letters and numbers after the `https://www.youtube.com/watch?v=`) and then appending that video ID to the end of `https://www.youtube.com/embed/[VIDEO ID HERE]`. 
   - tags _(optional)_: A list of genres, categories, or short phrases to identify your project. Tags are currently not used for anything.

![Code](https://github.com/gamespawn/gamespawn.github.io/blob/master/img/wiki/projects_2.png)

## Showing a New Project on the Website

Jekyll automatically searches through the `_projects` directory for new files, so you don't have to do anything special. The website will automatically generate a custom page for the project and add a listing to the Projects page.
