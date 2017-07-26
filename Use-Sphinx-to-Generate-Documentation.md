1. Install Sphinx:

   ```$ pip install Sphinx```

2. From the root of the project, create ```docs``` directory, and run ```sphinx-quickstart```:

   ```
   $ mkdir docs
   $ cd docs
   $ sphinx-quickstart
   ```

3. Generate module API docs:

    ```
    $ sphinx-apidoc -o source/ ../python_modules/
    ```

4. In ```conf.py``` file, uncomment and modify module path:

    ```python
    import os
    import sys
    sys.path.insert(0, os.path.abspath('../../'))
    ```

5. Install ```pandoc``` and convert ```README.md``` to ```README.rst```:

   ```
   $ brew install pandoc
   $ pandoc --from=markdown --to=rst --output=README.rst README.md
   ```

6. Add ```README.rst``` and ```modules.rst``` to ```index.rst```:
   
   ```rst
   .. toctree::
   :maxdepth: 2
 
   readme
   modules
   ```

7. Comment modules, classes, and functions following Sphinx Python Signature format:

    [Reference](http://www.sphinx-doc.org/en/stable/domains.html#signatures)

8. Make HTML documentation from ```docs``` directory:
   
    ```
    $ make html
    ```

9. Create and commit an empty ```.nojekyll``` file in ```docs``` and ```docs/build``` directory, otherwise any directory prefixed with ```_``` won't be recognized by GitHub Pages.

10. Create a redirecting ```index.html``` in the ```docs``` directory:

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <!-- HTML meta refresh URL redirection -->
        <meta http-equiv="refresh" content="0; url=./build/html/index.html" />
    <head>
    <body>
        <p>If not redirect automatically, click this: <a href="./build/html/index.html">Redirect</a></p>
    <body>
    </html>
    ```

11. Change GitHub repository Settings: GitHub Pages: Source: master branch /docs folder.

12. Every time to update documentation, in ```docs``` directory run:

    ```
    $ make clean
    $ make html
    ```
