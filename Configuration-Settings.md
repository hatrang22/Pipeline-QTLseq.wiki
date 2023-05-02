The configuration file **config.yaml** contains the paths to the sample file, data directory, and reference genome, as well as various parameters for SNP calling and QTLseq R. It may also include container paths and parameters for binding Singularity containers for software dependencies.

To adapt the analysis, you may need to modify the values of the parameters specified in the config file. By changing these parameters, you can customize the behavior of the analysis pipeline according to your needs.
1. Data parameters
   - samplesfile : It specifies the path to the sample sheet file in CSV format
    
   ``samplesfile : "mysamplesfile.csv"``
   
   - fq_dir: 

 

2. Singularity bind parameters and images location
3. Remove PCR duplicates parameters
4. GATK DP filtering parameters
5. Statistical parameters 