Welcome! Below you will find an overview of the development status and mission of this project.

## Special Note

While Tephra will make your life easier right away if you need to generate transposon annotations, it is in the early stages of development. Do not worry though, the project is public because certain features are well-tested and stable. However, there are some ambitious goals of this project that have not yet been obtained, so please keep an eye on the project for further updates.

## Usage

It is possible to run `tephra` for annotating just one type of transposon, or all known transposons. Let's see what this would look like.

    $ tephra
       tephra <command> 

    Available commands:

          commands: list the application's commands
              help: display a command's help screen

      classifyltrs: Classify LTR retrotransposons into superfamilies.
      classifytirs: Classify TIR transposons into superfamilies.
          findltrs: Find LTR retrotransposons in a genome assembly.
          findtirs: Find TIR transposons in a genome assembly.
         findtrims: Find TRIM retrotransposons in a genome assembly.
           maskref: Mask a reference genome with transposons.

As you can see, typing the command shows the available subcommands....

## Status
Command `tephra findltrs`
 - [x] Find all non-overlapping LTR retrotransposons under strict and relaxed conditions
   - [x] Classify LTR-RTs into superfamilies and families



## Development

All development happens on the `/develop` topic branches. The goal is for `master` to always pass the test suite, so please keep this in mind when adding features or bug fixes. Also, where possible, every new feature/command should have a new test file. 