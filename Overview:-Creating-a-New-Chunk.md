Our aim is to work through the ~185 files in the original GCAM data system, translating them one by one. This will work as follows:

1. You are assigned a file to translate. An new [issue](https://github.com/bpbond/gcamdata/issues) is opened and assigned to you. The issue title will be the name of the file in the original data system. **Please confirm (via a comment) that you accept.** Or...

2. You choose a file to translate. Consult as necessary with your manager; the most important criterion is that all of the file's inputs are available - i.e., it will be run by the driver! Open an issue with the name of your chosen file. **When the issue is assigned to you, start work.**

3. Use the contents of [R/sample-chunk.R](https://github.com/bpbond/gcamdata/blob/master/R/sample-chunk.R) as a template for your chunk (which normally become a single function in the new data system).

4. Put the template into an existing file, or, if necessary, create your own, following the existing naming scheme in the `R/` directory.

5. [[Define the chunk's inputs|Creating Chunk Inputs and Globals]].

6. Define the chunk's outputs, which should be identical to what the file produced in the original data system.

7. Translate (rewrite) the chunk into the new data system, following our common [[coding guidelines|Coding Guidelines and Style]]. See the page on [[Translation Tips]]. At the end of this step, your chunk runs (is called by the `driver()`) and passes all [[tests|What Chunks Get Tested On]].

8. Commit your work and open a Pull Request. This will initiate some automated tests, and trigger code review by at least two other people, who may request changes. Then watch your work get merged into the package's main branch.

Update your local repo and go back to step 1!
