The analysis pipeline can be run remotely on computing clusters and allow us to efficiently process and analyze our large dataset without the need for powerful local hardware. The pipeline is tested on two different clusters, ``Genotoul`` and ``GAFL``, as our computing resources.

If you want to perform the analysis on the ``Genotoul`` cluster, please make sure to include the following lines in the **run_ezqtlseq_pipeline.slurm** script:

```slurm
module load bioinfo/snakemake-5.8.1
module load system/singularity-3.5.3
```
Otherwise, if you are working on the ``GAFL`` cluster, there is no need to include these lines as the required modules are already included on this cluster.

**_IMPORTANT_**: Please make sure 

...

```bash
sbatch run_ezqtlseq_pipeline.slurm
```