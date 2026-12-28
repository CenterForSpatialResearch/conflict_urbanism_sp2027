---
layout: post
title:  "Tutorial - how to make a post on this site"
author: ""
---

This document contains instructions for how to create a page on this website.

The template for this website was developed by the [Columbia Center for Spatial Research](https://c4sr.columbia.edu) (CSR) based on the Minima [Jekyll](https://jekyllrb.com/) theme in order to facilitate creating collaborative student publications in our seminars each year.

It will walk you through how to compose a post using a simple markup language called markdown, and then how to upload it to this website, which is hosted on GitHub. For more on what Jekyll is or how to use it to build your own website, please refer to this great tutorial from the [Programming Historian](https://programminghistorian.org/en/lessons/building-static-sites-with-jekyll-github-pages).

By the end you will have a page of your own on the class website, which you will keep editing until it becomes your final project.

#### Before you begin

1. Sign up for an account at [github.com](https://github.com/) if you do not already have one.
2. Send your GitHub username to your instructor or TA, who will invite you to the class repository. **Accept the invitation** in the email from GitHub. You cannot upload anything until you do.
3. Download and install a text editor. We suggest [Visual Studio Code](https://code.visualstudio.com/). [Sublime Text](https://www.sublimetext.com/) also works well.

#### Step 1: get to know the site

Open both the class website and its GitHub repository in your browser. The website is built from the files in the repository. The folders to know are:

- `_posts` contains the markdown files that become individual pages on the website. Each project is one file.
- `images` is where the images go, in one folder per group.
- `_includes`, `_layouts`, `_sass`, and `assets` define the design of the site. **Please do not change anything in these folders**, because that changes everyone's pages.

#### Step 2: compose a new post

1. In the repository, open the `_posts` folder and click on the template, `2027-01-19-last-first.md`.
2. Click the **Download raw file** button at the top right of the file.
3. Rename the file you downloaded with today's date and your last names, with no spaces, like this: `2027-02-05-adams-baker.md`. The name must start with the date in this format, or the page will not appear.
4. Open the file in your text editor. The editor recognizes markdown and highlights its syntax:

    ![A markdown file open in a text editor, with the header at the top outlined][syntax highlight]

5. Edit the header, which is the part between the two lines of dashes:

    ```
    ---
    layout: post
    date:   2027-02-05
    image: "/conflict_urbanism_sp2027/images/last_first/thumbnail.png"
    title:  "Provisional Title of Your Final Project"
    author: "Jane Adams, Sam Baker"
    ---
    ```

    - leave `layout: post` as it is
    - change the date to today's date
    - leave the image as it is for now
    - change the title and the author, and keep the quotation marks around them

6. Replace the text below the header with your own. To practice, include:
    - a paragraph of text, such as your project proposal
    - a word in bold and a word in italics
    - a link to another website
    - (optional) a web map, embedded with an iframe

    The template shows the syntax for each of these. GitHub also has a [guide to markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

#### Step 3: add your images

1. Choose images that are in the [public domain](https://en.wikipedia.org/wiki/Public_domain), that you made, or that you have the rights to use.
2. On your computer, put them in a new folder named for your group, such as `adams_baker`. Use file names without spaces, such as `adams_map1.png`.
3. Make each image at least 740 pixels wide and, if you can, under 2 MB. GitHub's website will not accept a file over 25 MB. Upload videos to Vimeo or YouTube and embed them instead.
4. Add one **square** image, at least 300 pixels wide, to represent your project on the homepage. Name it `thumbnail.png`.
5. In the repository, open the `images` folder, click **Add file**, and then **Upload files**. Drag your whole folder into the window, write a short message describing what you added, and click **Commit changes**.
6. In your text editor, change the `image` line in your header so that it points to your thumbnail:

    ```
    image: "/conflict_urbanism_sp2027/images/adams_baker/thumbnail.png"
    ```

7. Add an image to the body of your post in the same way:

    ```
    ![Map of flood zones in Jamaica Bay](/conflict_urbanism_sp2027/images/adams_baker/adams_map1.png)
    ```

    The words between the [ ] describe the image for people who use a screen reader. The path between the ( ) must start with a `/`, and capital letters must match the file name exactly.

8. Save your file.

#### Step 4: upload your post

1. In the repository, open the `_posts` folder, click **Add file**, and then **Upload files**.
2. Drag your markdown file into the window, write a short message, and click **Commit changes**.
3. Wait 1-2 minutes, then refresh the class website. Your project should be on the homepage.

#### Step 5: make changes

Edit the file on your computer, save it, and upload it again as in Step 4. **Keep the file name exactly the same** so that the new version replaces the old one. If two of you are working on the page, agree on who uploads, because the last upload wins.

For a small correction you can also open your file on GitHub, click the pencil icon, make the change, and click **Commit changes**.

#### If something looks wrong

- **Your page is missing:** check that the file is in `_posts`, that its name starts with a date like `2027-02-05-`, and that it ends in `.md`.
- **The whole site has stopped updating:** the header of the last file uploaded probably has a mistake. Check for a missing quotation mark or a missing line of dashes.
- **An image is broken:** compare the path in your post with the folder and file name on GitHub, letter by letter.

______________________________________________________________________________________________________________


Tutorial written by Dare Brawley, for *Conflict Urbanism: Puerto Rico Now*, a spring 2019 seminar offered by the [Center for Spatial Research](https://c4sr.columbia.edu), and updated for spring 2027. More information about the 2019 course is available [here](https://c4sr.columbia.edu/courses/conflict-urbanism-puerto-rico-now).


[syntax highlight]: tutorial_img/tutorial_1_syntax_highlight.png
