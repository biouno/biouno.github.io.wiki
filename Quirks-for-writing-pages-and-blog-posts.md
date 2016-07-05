## 1. Links

The project directory structure gives an idea of how the web site is structured too. In the project root directory, you will find an index.md file. That file is rendered by Jekyll as index.html. Besides rendering the Mardown content as HTML, Jekyll also replaces variables by the right values.

In order to use links, you can use the variable **site.baseurl**. Like the following example.

    Follow the instructions <a href="{{ site.baseurl }}installing-plugins.html" title="Installing plug-ins">here</a> to install the plug-in.

Here, site.baseurl resolved to the root URL, which, by its turn, is also related to the project root directory. There you should find a file that matches the user request. In this case, installing-plugins.md.

## 2. Markdown and HTML

Even though you write pages and posts in Markdown, the content is rendered by Jekyll as HTML. It not only converts Markdown into HTML, but also replaces variables by its right values.