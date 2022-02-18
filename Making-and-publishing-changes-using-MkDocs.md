> The following page describes how to make and publish changes to the NHS Practitioners Guide using MkDocs. 

> :warning: **Warning:**  Before making changes, ensure you have read and understand the [Github workflow](https://github.com/NHS-Dev/NHS-Practitioners-Guide/wiki/GitHub-workflow) for the repository, and ensure MkDocs has been properly installed. 

## 1) Navigate to the forked GitHub repository 

Because the guide is already an MkDocs static site, there is no need to create a new project through the command line. To begin interacting with the guide, navigate to your local copy of the repository. 

```
$ cd Documents/NHS-practitioners-guide/NHS-Practitioners-Guide.io
```

## 2) Start the built-in development server to view the static site locally  

MkDocs contains a built-in development server that allows users to preview the documentation as it is worked on. To do so, ensure you are in the same directory as the configuration file (`mkdocs.yml`), and run the following command:

```
$ mkdocs serve 
INFO     -  Building documentation...
INFO     -  Cleaning site directory
INFO     -  Documentation built in 0.52 seconds
INFO     -  [09:35:09] Serving on http://127.0.0.1:8000/NHS-Practitioners-Guide/
```

Put `http://127.0.0.1:8000/NHS-Practitioners-Guide/` into a web browser to preview the current static site. The static site is reloaded each time a `.md` is saved.

> :warning: **Warning:** `mkdocs serve` will not reload when changing custom theme components (`.html`, `.css`, etc). The terminal window must be restarted, and `mkdocs serve` must be re-ran when these components are changed

## 3) Editing and creating `.md` content pages

### Editing pages  

To edit a page, simply open the desired `.md` file and make the appropriate changes to the documentation. Once the document is saved, the local development-server will reload and display the edited page. 

> **Note:** Some of the `.md` files contain html and JavaScript components for additional features and formatting. 

### Creating new pages 

New pages may be created by either copying one of the `.md` content templates into the `docs` directory, or by created a blank `.md` file within the same directory. Once a page is in the `docs` directory, it may be added to the `nav` setting within the configuration file, or linked within another `.md` page. This linking method is used within the `available-datasets.md`. For example, these two product pages are not included in the `nav` setting, but are linked using their relative pathways.

```
<li> <a href="./../products/DHPS/DHPS-3.1.0"> Deterministic Hydrologic Prediction System (DHPS) </a></li>
<li> <a href="./../products/HRDLPS/HRDLPS-2.0"> High Resolution Deterministic Prediction System (HRDLPS) </a></li>
```

> **Note:** files are not required to be listed in the `nav` configuration setting, and instead may be linked from a page using its relative pathway.

### `.md` meta data

Markdown files have a metadata section at the top of the page where the title of the page may be set, and where the template for each content page is set. Below is an example of a metadata section:

```
---
title: DHPS
template: content-template.html
---
```

## 4) Publishing Changes

MkDocs has a built-in function that is used to build and push code to the `gh-pages` branch, which is where the static webpage is maintained and hosted by GitHub pages. To publish changes to the `gh-pages', use the following command:

```

$ mkdocs gh-deploy

INFO     -  Documentation built in 0.67 seconds
INFO     -  Copying '/mnt/c/Users/DisherB/Documents/NHS-practitioners-guide/forked_guide/NHS-Practitioners-Guide/site'
            to 'gh-pages' branch and pushing to GitHub.
Username for 'https://github.com':

```

By default, the command will update the `gh-pages` branch on your forked repository. A pull request can be created to update the branch as needed.
