Our aim is to work through the ~185 files in the original GCAM data system, translating them one by one. Assuming [[you are already set up|Getting Started]], this will work as follows:

1. You are given a file to translate, and a new [issue](https://github.com/bpbond/gcamdata/issues) is opened and assigned to you. The issue title will be the name of the file in the original data system. **Please confirm (via a comment) that you accept.** Or...

2. You choose a file to translate. Consult as necessary with your manager; the most important criterion is that all of the file's inputs are available - i.e., it will be run by the driver! Open an issue with the name of your chosen file. **When the issue is assigned to you, start work.**

3. Create a Git branch using the [command line](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) or GitHub client. 

3. Use the contents of `R/sample-chunk.R` ([link](https://github.com/bpbond/gcamdata/blob/master/R/sample-chunk.R)) as a template for your chunk (which normally become a single function in the new data system).

4. Put the template into an existing file, or, if necessary, create your own, following the existing naming scheme in the `R/` directory.

5. Chunks' names must follow the following convention: "module_" + _name of module_ (energy, emissions, etc.) + "_" + _name of file in the original data system_ (without the ".R" extension). For example: `module_energy_LA113.MSW`. **This is required**, because it's how the [[Driver]] is able to automatically find chunks to run.

6. Edit the chunk (function) documentation - the Roxygen2 header at the top. This is important and is [[tested|Chunk Testing]] and reviewed! Describe, succinctly but clearly, what the chunk does.

7. [[Define the chunk's inputs|Chunk Inputs and Globals]] and outputs. These are identical to what the file read in/produced in the original data system.

8. Translate (rewrite) the chunk into the new data system, following our common [[coding guidelines|Coding Guidelines and Style]]. See the page on [[Translation Tips]]. At the end of this step, your chunk runs (is called by the `driver()`), passes all [[tests|Chunk Testing]], and produces [[well-documented|Documentation]] data.

9. Commit your work and open a Pull Request with the name of the chunk, referencing the issue number (step 1 above). This will initiate automated tests, and trigger code review by at least two other people, who may request changes. Then watch your work get merged into the package's main branch.

Update your local repo and go back to step 1!