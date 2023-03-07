Please edit and add your suggestions

***

**Week 1**

***

#### Discuss development workflows
* How to properly create issues
* How to make better use of tags (see [this](https://robinpowered.com/blog/best-practice-system-for-organizing-and-tagging-github-issues/))
* How to work collaboratively on a feature
* If PR is updated, leave a comment if you need to inform others - otherwise nobody will be notified
* Collect various useful tips and tricks in one place on Wiki
* README.md and CONTRIBUTING.md bikeshedding
* Started here: https://github.com/gap-system/gap/wiki/FAQ (see also https://github.com/gap-system/gap/wiki in general)

#### Review old issues from github 
* close the ones that are dead.
* check whether bugs still exist
* etc.

#### GAP Coding Style conventions for the kernel and the library
* Canonical file headers
* Tools to validate/fix formatting?
* Do not mix cleaning up whitespaces with other changes
* Policy about extra spaces at the end of the line
* Writing up a proposal specifying this (see https://github.com/gapdays/gap-sage-days2016/wiki/Code-formatting)

#### Documentation sprints
* GAP Development manual
* Documentation for package authors
* Split the appendix of the Example package into a proper documentation for writing packages (as part of GAP ref manual, or a new GAP "package" manual?): (see see https://github.com/gap-system/gap/pull/484)

#### Work on GAP packages:
* kbmag: create GitHub repository, apply fixes, make new release (see https://github.com/gap-packages/kbmag)
* cohomolo: create GitHub repository, apply fixes, make new release (see https://github.com/gap-packages/cohomolo)
* Example: add an example of a package with a kernel module (it's already in the development version, but not in the released one)
* Data structures package (Markus)
* Richard's finite fields code, maybe as example for RegisterPackageTNUM? (Markus)
* Digraphs package (James) - see http://www-groups.mcs.st-andrews.ac.uk/~jamesm/digraphs.php
* orb: further progress (see https://github.com/gap-packages/orb)
* Vector enumeration (see https://github.com/gap-packages/ve)
* Get more packages migrated under https://github.com/gap-packages

#### GAP website
* Move GapWWW and Mixer repositories to GitHub (see https://github.com/gap-system/GapWWW and https://github.com/gap-system/Mixer)
* Hack the current front page to make it look more modern, or
* Start a new website?

#### Commit mailing list
* Now at https://gap-system.org/mailman/listinfo/commit

#### Regression tests
* Code coverage: set up regular check with Jenkins and publishing the results
* Improve code coverage
* Testing critical pull requests on Jenkins prior to merging them
* Improving Travis CI job to run standard tests for GAP packages
* Better documentation coverage (including more ManSections with examples)
* Making more use of Docker (needs container for GAP.dev)
* Unifying manual examples with testfile tests

***

**For both weeks**

***
 
#### Work on converging GAP and HPC-GAP
* See [Unifying GAP4 and HPC GAP](https://github.com/gap-system/gap/wiki/Unifying-GAP4-and-HPC-GAP) from GAP Wiki
* Adapting GAPDoc to HPC-GAP (see [this issue](https://github.com/gap-system/gap/issues/34) for changes needed)
* Modularising GAP parser/reader/UI and 
* Connecting Jupyter to HPC-GAP as a multithreaded UI
* Testing and adapting packages for HPC-GAP
* How to run regression tests in parallel
* New abstractions such as caching to hide as much thread-specific machinery as possible
  in the library
* Fully integrating the documentation

#### Understanding libGAP
* make it a part of the release workflow for GAP 4 
* adapt it to work with HPC-GAP
* exploring the idea of a 3 way merge to produce a single source
   from which GAP, HPCGAP and libGAP can all be built

#### Webgap effort with Manuel Martins
* We hope that Manuel will attend the GAP-Sagedays,
  and him and Markus can advance the effort to deploy GAP and HPC-GAP
  as a Cloud/Webservice (and provide an installable webservice). 

***

**Week 2**

***

#### Welcome to new contributors to our systems
* How to make your first contribution to GAP
* How to make your first contribution to SageMath

#### Discuss student projects like XGAP.
* When do we have next Google Summer of Code?

#### GAP packages in Sage.
* Making more GAP packages available in Sage
* Ideally, it would have been much easier if GAP had functionality to install packages, akin to Python's pip...

#### Further integration/avoidance of code duplication; 
* e.g. could GAP interface to Normaliz be used in Sage with minimum effort?

#### Training materials for the next CoDiMa Training School
* GAP Software Carpentry lesson - contributors welcome (see https://github.com/carpentries-incubator/gap-lesson)
* SageMath Software Carpentry lesson - initial setup (done at https://github.com/carpentries-incubator/sage-lesson) 

#### Final reporting 
* Write a report and/or blog post together, while we all will be there