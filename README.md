# Conflict Urbanism 2027

The class website for the Spring 2027 Conflict Urbanism seminar. Students add their projects as pages, and GitHub Pages publishes them.

It is built on the [course publication template](https://github.com/CenterForSpatialResearch/template_site) by the Columbia Center for Spatial Research, and follows the [2025 class site](https://github.com/CenterForSpatialResearch/conflict_urbanism_sp2025).

**Students:** start with [the tutorial](tutorial_making_posts.md) and [the template page](_posts/2027-01-19-last-first.md).

## Setting up (instructor or TA)

1. Create a new **public** repository named `conflict_urbanism_sp2027`, with nothing in it. The name matters, because the image links use it.
2. Upload the contents of this folder to it.
3. Go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then the `main` branch and the `/ (root)` folder, and save.
4. After a few minutes the site is at `https://<account>.github.io/conflict_urbanism_sp2027/`.

## Adding the TA and students

Collect everyone's GitHub username. Go to **Settings > Collaborators** and invite each person with write access. They have to accept the emailed invitation before they can upload.

Anyone with write access can change any file. If something is changed by accident, open the file, click **History**, and copy back the earlier version.

## What to edit

| To change | Edit |
| --- | --- |
| The TA's name, instructor, contact, site title, footer text | `_config.yml` |
| The course description | `about.md` |
| The student instructions | `tutorial_making_posts.md` |
| The template page | `_posts/2027-01-19-last-first.md` |

Once student projects are up, delete the template page from `_posts` so it no longer appears on the homepage.

If the repository is renamed, change `baseurl` in `_config.yml` and replace `conflict_urbanism_sp2027` in the image links in `_posts`.

## Keeping the site small

GitHub limits a published site to 1 GB and refuses any file over 100 MB. Ask students to keep images under about 2 MB and to put videos on Vimeo or YouTube.

## Previewing on your own computer (optional)

With Ruby installed, run `bundle install` and then `bundle exec jekyll serve`, and open the address it prints.
