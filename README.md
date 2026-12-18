# Personal website — Csaba Biro

A plain static website. No JavaScript, server-side code, packages, build step,
CMS, external fonts, or other dependencies.

## Files

- `index.html`: Home
- `research.html`: Recent papers, preprints, supplementary video
- `notes.html`: Informal mathematical papers and notes
- `personal.html`: Sailing and sourdough
- `translations.html`: Literary translations
- `links.html`: External links
- `style.css`: Shared design for every page
- `papers/`, `notes/`, `media/`, `recipes/`, `translations/`: Content directories

The empty directories have `.gitkeep` files so Git tracks them. Comments in
the HTML show exactly where to add real links and content. They are not
visible on the website. Remove temporary “to be added” notices as content
is supplied.

## Preview locally

Open index.html in a browser, or run the following in this directory:

    python3 -m http.server 8000

Open http://localhost:8000/ in a browser. Stop the server with Ctrl-C.

## Editing

Use any text editor, e.g. Mousepad, Vim, or Emacs.
To change design across the site, edit style.css. To add a new top-level
page, copy an existing HTML file, change its title and body, and update
the menu in each top-level HTML file. Set aria-current="page" on the
current page's menu item.

To add a paper, copy its PDF to papers/, then copy and edit a sample
paper entry in research.html. Relative paths keep the site portable.
Use author versions of papers that you have permission to distribute.
For new nested HTML pages, reference the stylesheet with ../style.css
and adjust menu links to point up one directory.

## GitHub and Porkbun

Create an empty repository in your GitHub account. From this folder:

    git init -b main
    git add .
    git commit -m "Initial personal website"
    git remote add origin YOUR_GITHUB_REPOSITORY_URL
    git push -u origin main

In Porkbun, open Domain Management, then the Static Hosting settings for
your domain. Under GitHub Connect, authorize only the new repository.
Select that repository and its main branch.

Official instructions:
https://kb.porkbun.com/article/145-how-to-connect-static-hosting-to-github

After that, normal edits can be deployed simply by committing and pushing:

    git add .
    git commit -m "Update website"
    git push

The main branch is the live version after connection. Check new files
locally before pushing. Never commit credentials, private documents,
or manuscripts you are not ready to share. Confirm rights before making
the Neruda translation or any third-party material publicly accessible.
Check GitHub and Porkbun size constraints before uploading the movie.

## Before publishing

- Review the site title, biographical text, and academic email.
- Replace draft notices and HTML comment examples with actual content.
- Confirm all links, citations, accessibility text, and distribution rights.
- Confirm the desired Math Olympiad link and whether to list regatta years.
- Put all public site files at the root of the repository.
