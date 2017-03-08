# DSR training part 2

The goal in this training is to get you set up and understand how the Data System Rewrite process will work.

## Getting Started

Please see the [[Getting Started]] page for a list of setup activities you'll need to do on your primary work computer.

## An introduction to the `gcamdata` repository

(show them around)

## Invoking and testing the data build system

(demonstrate)

## Translating a 'chunk' of code

### 1. OPEN an issue

(Or one will be opened for you, assigned to you). This can be done [here](https://github.com/JGCRI/gcamdata/issues). This issue should be titled with the NAME of the chunk and will be assigned to you. This is really important as it's our centralized way to track who is working on what.

Make a branch?

### 2. FIND your code

* in the `gcamdata` repository (the new system)
* in the `old-data-system` repository (the old system, integration branch)

### 3. What's been set up for you

* framework
* inputs calls (but this has been done by a script, so check!)
* comment-out code
* sample output calls with a flag NO_CHECK attached to the data

### 4. What you have to do

* Remove "_DISABLED" from chunk name. This means the driver will start to call this chunk.

See Wiki pages on X, Y, and Z.

### 5. Translate the code

#### 5a. Inputs

These should be set up for you, but this has been done by a script that might make mistakes. So we start by checking.

#### 5b. Stepping through code

Driver() -> x
my_chunk(x)
step through new and old

If it's a big chunk, make commits as you go.

#### 5c. Outputs

Think about form of output

### 6. Test your code

* driver()
* Invoking tests
* Check package

### 7. Commit and sync (open a PR)
