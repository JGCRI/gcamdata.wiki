Steps:

1. Use the contents of `R/sample-chunk.R` ([link](https://github.com/bpbond/gcamdata/blob/master/R/sample-chunk.R)) as a template for your chunk (which normally become a single function in the new data system).

2. Copy the template into an existing file, or, if necessary, create your own, following the existing naming scheme in the `R/` directory.

3. Chunks' names must follow the following convention: "module_" + _name of module_ (energy, emissions, etc.) + "_" + _name of file in the original data system_ (without the ".R" extension). For example: `module_energy_LA113.MSW`. **This is required**, because it's how the [[Driver]] is able to automatically find chunks to run.

4. Edit the chunk (function) documentation - the Roxygen2 header at the top. This is important and is [[tested|Chunk Testing]] and reviewed! Describe, succinctly but clearly, what the chunk does. Enter your initials next to `@author`.

5. [[Define the chunk's inputs|Chunk Inputs and Globals]] and outputs. These are identical to what the file read in/produced in the original data system.

6. Translate (rewrite) the chunk into the new data system, following our common [[coding guidelines|Coding Guidelines and Style]]. See the page on [[Debugging Tips]]. 

7. Look for bugs, weaknesses, and efficiencies to be gained in the code. These should all be documented in the [[issues system|Using Issues Effectively]].

7. At this point, your chunk runs (is called by the `driver()`), passes all [[tests|Chunk Testing]], and produces [[well-documented|Documentation]] data.
