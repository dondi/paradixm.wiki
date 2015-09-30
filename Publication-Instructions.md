The source code (based on Jekyll) to the Paradixm component catalog is located in the _site/_ folder. To work on the catalog, edit the files in that folder.

To “publish” the Paradixm component catalog onto GitHub Pages, commit your changes to _site/_ then issue the following command from the top of the repository:

    git subtree push --prefix site origin gh-pages

In other words, the `gh-pages` branch is a mirror of the _site/_ folder.
