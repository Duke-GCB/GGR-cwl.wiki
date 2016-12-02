# GGR-cwl User Guide

CWL workflows are decoupled and independent of the platform in which they are run. The [CWL group](http://www.commonwl.org) provides detailed User Guides full of examples for each release of the standard (e. g. draft-3, v1.0) that should allow you to navigate the challenges of writing your own pipelines. But if you are new to CWL you might be missing some **real life** examples of how to use those documents. The reference implementation `cwltool` unfortunately does not include a wiki at the moment.

This wiki will walk you through the steps in order to run the pipelines used in the GGR project, using a [flavored version of cwltool](https://github.com/alexbarrera/cwltool) compatible with non cloud-based systems like HPC. 

### GGR Worflows are written in draft-3 syntax
Our group was an **early adopter of CWL** even before the first official release of the standard (`v1.0`). Around that time, `draft-3` was the latest edition, and that is why all the command line tools and workflows are written in `draft-3` syntax. 

There are a lot of differences between the `draft-3` and `v1.0`, not only syntactic, that will require a more careful look before upgrading the workflows to `v1.0`.

## Table of Contents

* [[0. Required Software|Required Software]]
* [[1. Setting up the Environment|Setting up the Environment]]
* [[2. Using cwltool|Using cwltool]]

