Merging multiple BUSCO completeness estimations for multiple Assemblies.

```
usage: busco_merge [-h] busco_folder

Merging BUSCO results from several assemblies

positional arguments:
  busco_folder  A folder containing BUSCO output folders

options:
  -h, --help    show this help message and exit
```

**Examplary output**

![](https://github.com/SimonHegele/SSfSBT/blob/main/figures/merged_busco_results.png)

```
    C  C (s)  C (M)   F     M   C %  C (S) %  C (M) %   F %   M %                          file
1  85     57     28  58  3211  80.0     60.0     20.0  10.0  10.0  Assembly_1/transcripts.fasta
2  85     57     28  58  3211  50.0     25.0     25.0  25.0  25.0  Assembly_2/transcripts.fasta
0  85     57     28  58  3211   2.5      1.7      0.8   1.7  95.8  Assembly_3/transcripts.fasta
```

