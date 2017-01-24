Our aim is to work through the ~185 files in the original GCAM data system, translating them one by one. Assuming [[you are already set up|Getting Started]], this will work as follows:

1. You are given a file to translate, and a new [issue](https://github.com/bpbond/gcamdata/issues) is opened and assigned to you. The issue title will be the name of the file in the original data system. **Please confirm (via a comment) that you accept.** Or...

2. You choose a file to translate. Consult as necessary with your manager; the most important criterion is that all of the file's inputs are available - i.e., it will be run by the driver! Open an issue with the name of your chosen file. **When the issue is assigned to you, start work.**

3. Create a Git branch using the [command line](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) or GitHub client. 

4. [[Translate the chunk|Workflow - translation]].

5. [[Test your code|Chunk Testing]].

6. Commit your work and open a Pull Request with the name of the chunk, referencing the issue number (step 1 above). This will initiate automated tests, and trigger code review by at least two other people, who may request changes. Then watch your work get merged into the package's main branch.

Switch back to `master`; delete the old branch; update your local repo; and go back to step 1!