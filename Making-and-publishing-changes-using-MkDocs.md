> The following page describes how to make and publish changes to the NHS Practitioners Guide using MkDocs. 

> **Note:** Before making changes, ensure you have read and understand the [Github workflow]() for the repository, and ensure MkDocs has been properly installed. 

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

Put `http://127.0.0.1:8000/NHS-Practitioners-Guide/` into a web broswer to preview the current static site. This can be used 

> :warning: **Warning:** `mkdocs serve` will not reload when changing custom theme components (`.html`, `.css`, etc). The terminal window must be restarted, and `mkdocs serve` must be re-ran when these compontents are changed

## Editing and creating `.md` content pages

### Editing pages  

To edit a page, simply open the desired `.md` file and make the appropriate changes to the documentation. Once the document is saved, the local development-server will reload and display the edited page. 

> **Note:** Some of the `.md` files contain html and JavaScript components for additional features and formatting. 

### Creating new pages 

New pages may be created by 


### `.md` meta data

Markdown files have a metadata section at the top of the page where the title of the page may be set, and where the template for each page is list