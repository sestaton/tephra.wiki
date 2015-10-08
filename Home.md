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

      classifyltrs: Classify LTR retrotransposons into superfamilies and families.
   classifytirs: Classify TIR transposons into superfamilies.
  findhelitrons: Find Helitons in a genome assembly.
       findltrs: Find LTR retrotransposons in a genome assembly.
       findtirs: Find TIR transposons in a genome assembly.
      findtrims: Find TRIM retrotransposons in a genome assembly.
      illrecomb: Characterize the distribution of illigetimate recombination in a genome.
         ltrage: Calculate the age distribution of LTR retrotransposons.
        maskref: Mask a reference genome with transposons.
        sololtr: Find solo-LTRs in a genome assembly.

As you can see, typing the command shows the available subcommands....

## Status
Command `tephra findltrs`
 - [x] Find all non-overlapping LTR-RTs under strict and relaxed conditions
 - [x] Filter elements by quality score, retaining the best elements
 - [x] Generate combined GFF3 of high-quality LTR-RTs
 
Command `tephra findtirs`
 - [x] Find all non-overlapping TIR elements passing thresholds
 - [x] Generate combined GFF3 of high-quality TIRs

Command `tephra findhelitrons`
 - [x] Find helitrons in reference sequences with HelitronScanner
 - [x] Generate GFF3 of full-length helitrons
 - [ ] Annotate coding domains in helitrons and include domains in GFF 

Command `tephra findtrims`
 - [x] Find all non-overlapping TRIMs under strict and relaxed conditions
 - [x] Filter elements by quality score, retaining the best elements
 - [x] Generate combined GFF3 of high-quality TRIMs

Command `tephra findillrecomb`
 - 

Command `tephra ltrage`
 - [x] Calculate age for each LTR-RT
 - [ ] Take substitution rate as an option

Command `tephra maskref`
 - [x] Generate masked reference from custom repeat library 

Command `tephra sololtr`
 - [x] Create HMM of LTRs for each LTR-RT
 - [x] Search masked ref with LTR HMM
 - [ ] Create GFF with SO terms of solo-LTRs

Command `tephra classifyltrs`
 - [x] Classify 'best' LTR-RT elements into superfamilies based on domain content and organization
 - [x] Classify elements into families based on cluster organization; Generate FASTA for each family
 - [x] Create singletons file of ungrouped LTR-RT sequences
 - [x] Create FASTA files of exemplars for each LTR-RT family

Command `tephra classifytirs`
 - [x] Classify 'best' TIR elements into superfamilies based on domain content, TSD, and/or motif
 - [ ] Group TIR elements into families based on TIR similarity 

## Development

All development happens on the `/develop` topic branches. The goal is for `master` to always pass the test suite, so please keep this in mind when adding features or bug fixes. Also, where possible, every new feature/command should have a new test file. 