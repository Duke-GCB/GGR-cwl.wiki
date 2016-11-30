# Workflow and CLT inputs
When using `cwltool` workflows and command-line tools (CLTs) can be preceded by configuration options (for more details, run `cwltool -h`). After the workflow of CLT, users have the option of specify the expected arguments or supply a JSON describing the input files and parameters. Conceptually,

    cwltool [conf. options] workflow.cwl [--arg1 <value1> [...] | inputs.json]

Realistically, users will almost always prefer to store their parameters and arguments in JSONs, so that no information is lost.

In the GGR-cwl project, we facilitate the creation of JSON files with a simple Python utility that takes a tab-delimited file and produces JSON(s) file(s). It uses templates for each of the experiments (e.g. [RNA-seq](https://github.com/Duke-GCB/GGR-cwl/blob/master/json-generator/templates/rna-seq.j2), [ChIP-seq](https://github.com/Duke-GCB/GGR-cwl/blob/master/json-generator/templates/chip-seq.j2)), which contains reference files that should be adapted.

# Running cwltool
TODO