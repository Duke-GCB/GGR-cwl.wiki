# Workflow and CLT inputs
When using `cwltool` workflows and command-line tools (CLTs) can be preceded by configuration options (for more details, run `cwltool -h`). After the workflow of CLT, users have the option of specify the expected arguments or supply a JSON describing the input files and parameters. Conceptually,

    cwltool [conf. options] workflow.cwl [--arg1 <value1> [...] | inputs.json]

Realistically, users will almost always prefer to store their parameters and arguments in JSONs, so that no information is lost. In the GGR-cwl project, we facilitate the creation of JSON files with a simple Python utility that takes a tab-delimited file with information about the samples and produces JSON(s) file(s). It uses templates for each of the experiments (e.g. [RNA-seq](https://github.com/Duke-GCB/GGR-cwl/blob/master/json-generator/templates/rna-seq.j2), [ChIP-seq](https://github.com/Duke-GCB/GGR-cwl/blob/master/json-generator/templates/chip-seq.j2)), which contains reference files that should be adapted.

Here is an example with real data associated with the GGR project:

    python json-generator/run.py \
    --metadata-type chip-seq \
    --metadata-file json-generator/examples/chip_seq_Lerchter_3153_160217A3.txt \
    --data-dir /path/to/data/ \
    --mem 16000 \
    --nthreads 16 \
    --outdir out

which will produce JSON(s) with all the necessary arguments to run `cwltool` for each pipeline subtype:

    out/chip_seq_Lerchter_3153_160217A3-se-narrow-with-control.json
    out/chip_seq_Lerchter_3153_160217A3-se-broad-with-control.json

For a complete list of workflows and subworkflows, see <https://github.com/Duke-GCB/GGR-cwl/blob/master/README.md>

__Parallel processing__
At the time of writing this wiki, Toil is not ready for production to fully take advantage of the Slurm HPC cluster available at Duke GCB (more on this [[here|https://github.com/Duke-GCB/GGR-cwl/wiki/Setting-up-the-Environment#using-the-cwltool-in-a-slurm-cluster]]).

A suboptimal solution is to run multiple `cwltool` instances in parallel instead. This means that instead of relying in a CWL runner that can work directly with the HPC scheduler (as Toil does), multiple individual `cwltool` commands will be run. The main problem with this solution is that each job will have to request the memory and threads needed to run the most computationally intensive tool of the workflow. Regardless of the individual requirements of each tool, the job will allocate the same memory and threads.

Still, it might be a good idea to speed things up. Just add `--separate-jsons` to the `json-generator/run.py` command and each JSON will contain only a target sample, adding a numerical suffix to the JSON name, which might come handy if your HPC system supports [array jobs](https://slurm.schedmd.com/job_array.html).
