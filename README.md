# Onewaw Studios website

- `index.html`: the website
- `content.json`: every video, title and line of text on it
- `.pages.yml`: the edit form your client sees in Pages CMS
- `images/`: cover images, with brand logos in `images/logos/`
- `clips/`: short silent MP4 clips

## Put it online (once)

1. Create a GitHub repository and upload everything in this folder, including `.pages.yml`.
   Some computers hide files whose names start with a dot. If it is missing, use
   **Add file > Create new file** on GitHub, name it `.pages.yml`, and paste the contents in.
2. In Vercel, choose **Add New > Project** and import the repository.
   Framework preset: **Other**. Leave the build settings empty, then deploy.
3. Add the client's domain in the Vercel project's domain settings.

## Set up the editor (once)

1. Go to https://app.pagescms.org and sign in with GitHub.
2. Install its GitHub app on this repository only, then open the project.
3. Under **Collaborators**, invite the client's email address. They do not need GitHub.

## Change a video (the client, any time)

1. Upload the film to YouTube or Vimeo and copy its link.
2. Open the project in Pages CMS and choose **Website**.
3. Open the film, paste the link into **Video link**, and save.

The website updates by itself shortly afterwards. Drag films to reorder them.
If the cover image is left empty, the video's own thumbnail is used.

Film shapes: choose **Wide** or **Tall** (9:16) for each film. The grid arranges itself, and
films take turns to grow. Add or remove as many as you like; six to twelve looks best.

For a film to move in the grid all the time, also add a **Silent grid clip**: a short MP4,
5 to 15 seconds and under 5 MB. Without one, a YouTube or Vimeo film plays only when it grows.

Each vertical reel shows the client's logo. Use a **PNG or SVG with a transparent background**;
the site turns it white. If there is no logo, the brand name is shown instead.

Unlisted YouTube and Vimeo videos work. Private ones do not, and embedding must be allowed.
