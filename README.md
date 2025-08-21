NoteTaker v0.1

Goals of project:

-  Application that allows for notes to be taken using Markdown.
-  Use [Multimarkdown v6](https://fletcher.github.io/MultiMarkdown-6/MMD_Users_Guide.html) for maximum feature set. See
-  Developed in Python with a tKinter app for a front end and a Flask backend.
-  Backend hosted in AWS.
-  Note files (markdown files) stored in AWS S3.
-  Notes can be organized into Notebooks, with folders and subfolders.
-  Notes can be tagged using custom tags.
-  CRUD on notes

Building

1. **Multimarkdown-6**

   Markdown is transcribed to HTML for display using [MultiMarkdown v6](https://github.com/fletcher/MultiMarkdown-6). This needs
   to be built from source. The current build instructions are as follows:

   ```bash
   > git pull
   > cd MultiMarkdown-6
   > make clean
   > cd build
   > make clean
   ```

   The resulting executable is at MultiMarkdown-6/build/multimarkdown. You will need to place this in a location that is
   in your PATH environment variable.

2.
