An example of a correct sample file is provided in the **samples.csv** file of the Git repository, which contains 4 columns:
- ``SampleName``: Specifies bulk names, including ``P1`` (for Parent 1), ``P2`` (for Parent 2), ``R`` (for Resistance), ``S`` (for Sensitivity)
- ``mode``: Sequencing mode. The valid modes are: ``PE`` (Paired-End), ``SE`` (Single-End), ``SPET`` (Single Primer Enrichment Technology with UMI), and ``SPETNOUMI`` (Single Primer Enrichment Technology without UMI)
- ``fq1``: Forward reads (R1) sequencing data filename(s), which are required for all sequencing modes
- ``fq2``: Reverse reads (R2) sequencing data filename(s), which are only required for PE and SPET with UMI modes

| SampleName | mode | fq1 | fq2 |
| ---------- | ---- | --- | --- |
| P1 | SPETNOUMI | R1-P1.fastq.gz |
| P2 | PE | R1-P2.fastq.gz | R2-P2.fastq.gz |
| R | SPET | R1-R.fastq.gz | R2-R.fastq.gz |
| S | SPET | R1-S.fastq.gz | R2-S.fastq.gz |

Note that the QTLseq analysis pipeline is capable of processing multiple input files for each sample simultaneously, if needed. To specify multiple input files for a sample in the sample file, simply separate them with a semicolon (;) in the ``fq1`` and ``fq2`` column.

Appart from using a text editor or Excel, you can also generate automatically your sample file by using a Python script **gen_samples.py** by running this following command:
```bash
python gen_samples.py
```

_**IMPORTANT:**_ 
Please make sure the order of input files specified in the ``fq1`` column of the sample file need to corresponds correctly with the order of input files in the ``fq2``. If you are working with SE or SPET without UMI, the ``fq2`` column can be left empty.