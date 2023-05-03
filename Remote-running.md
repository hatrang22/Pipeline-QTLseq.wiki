The pipeline was remotely run on clusters, with jobs submitted and monitored using job scheduler software. This allowed us to efficiently process and analyze our large dataset without the need for powerful local hardware
To perform the analysis pipeline, we utilized two different clusters, **Genotoul** and **GAFL**, as our computing resources.

If you want to perform the analysis on the **Genotoul** cluster, please make sure to uncomment the these command

```slurm
module load bioinfo/snakemake-5.8.1
module load system/singularity-3.5.3
```
These commands are located in run_ezqtlseq_pipeline.slurm file and are commented out if you work in **GAFL** cluster. 


...
```bash
sbatch run_ezqtlseq_pipeline.slurm
```