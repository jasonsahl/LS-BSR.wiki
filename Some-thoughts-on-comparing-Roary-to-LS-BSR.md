When the Roary paper (https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4817141/) came out and reported differences between the size of the core genome between LS-BSR and Roary, I didn't think too much about it, as you will often see differences between methods on different datasets. However, I just reviewed a paper that made a blanket statement that Roary is more accurate than LS-BSR and is also much faster. This made me revisit the Roary paper and investigate these results using updated versions of both software packages. **The purpose of this re-analysis is not a rebuttal of the results presented in the Roary paper, but represents an update using recent versions of both software packages**.  

**Concern 1: LS-BSR overclusters sequences**. In Table 1 of the Roary manuscript, the results clearly show that the USEARCH method in LS-BSR seems to overcluster simulated genome datasets. Without knowing which version of USEARCH was used, it's hard to reproduce these results, although USEARCH is the likely culprit. Also, LS-BSR has changed substantially since this test. I tested the most recent implementation of LS-BSR to see if this is a lingering problem or has been resolved with software updates. I received the 12 simulated genomes in the Roary paper from the authors. The following tests were performed with the following software versions:  

MMseqsv2: 10.6d92c  
BLAT: v.36x2  
VSEARCH: v2.13.6_linux_x86_64  
CD-HIT: v4.8.1  
BLAST+: 2.9.0+  
Prodigal: V2.6.3  
Diamond: v0.9.24.125  

I ran LS-BSR using all 3 clustering methods in conjunction with all aligners. In all cases, the results were better than what was described in the Roary paper, although the pan/core genome numbers didn't match exactly with what was reported by Roary. VSEARCH returned a smaller pan-genome than the other clustering methods.  

Roary was run (v 3.13.0) with the following parameters:  
`time roary -o roary_out -f . -cd 100 -p 4 gff_files/*gff`  

The time comparisons between pipelines showed that Roary did run faster than any cluster/alignment combinations in LS-BSR. In general, LS-BSR found 1 extra core gene compared to Roary and one less pan gene. To investigate further, I re-ran Roary to force the creation of the pan_genome_reference.fa file (using -e flag):

`roary -o roary_out -f . -cd 100 -p 4 -e gff_files/*gff`  
Using this method took significantly longer:  
real	2m18.592s  
user	6m16.162s  
sys	0m43.301s  

One of the proteins had 2 AA mismatches to the centroid produced by LS-BSR, which likely explains the differences in pan-genome numbers. Overall, such a small difference on a clustering of very similar proteins doesn't suggest that Roary is demonstrating significantly-enhanced accuracy. The Roary results using the tested version differs than what is reported in the publication.

We also ran a couple of other pangenome tools, Pirate (v) and Panaroo (v0.1.0):  

Panaroo was run with the following command:  
`time panaroo -i gff_files/*gff -o panaroo_output -t 4 --mode relaxed`  

PIRATE was run with the following command:  
`time PIRATE -i gff_files/ -t 4`

Results of this analysis are shown here:  
[[images/BSR.png]]

**Thoughts on issue 1**  
Differences were observed in LS-BSR using different clustering methods and aligners, although the extent of the issue using updated clustering methods and LS-BSR source code has resulted in improved results compared to the USEARCH overclustering problem reported in the Roary manuscript. USEARCH has been retired in the recent LS-BSR release in favor of MMseqs2. 

**Concern 2: LS-BSR is significantly slower than Roary**. Table 2 in the Roary paper demonstrates that LS-BSR is significantly slower than Roary. If LS-BSR is used with TBLASTN, this wouldn't be surprising to me as TBLASTN performs 6 frame translations on each genome while Roary uses BLASTP. Additionally, the comparison of LS-BSR and Roary may not have been an apples to apples comparison as LS-BSR uses FASTA files (not annotated) and Roary uses GFF files. LS-BSR predicts coding regions with Prodigal, so that step is part of the pipeline and should be part of the time comparison. Roary requires gff files which means that genomes must be previously annotated (e.g using Prokka): annotations are not always publicly available. Running Prokka on 184 Salmonella genomes described below took between 5-12 minutes per genome to annotate (average was 7.2m). Running this on a cluster still took a significant amount of time and would be much worse on a single machine/laptop. Total system time to run all annotations was 1423 minutes (~24h) for 184 genomes; this was performed by adding the real time taken for each job and summing all values. Prokka was run with the following command:  
`time prokka --outdir prefix.prokka --prefix prefix --locustag prefix --genus Salmonella --species enterica --usegenus --force prefix.fasta`    

As a direct comparison, we downloaded SRA data from the study described in the Roary paper (ERP001718). We assembled all genomes with SPAdes and removed a number of assemblies (n=16) with a very small assembly size. This left us with 184 S. enterica genomes (https://gist.github.com/jasonsahl/d61b3c6762ca43080bb666c63c255c42). I ran these through LS-BSR with the following command:  

`time python ls_bsr.py -d fastas/ -b blat -c mmseqs -p 8 -x mmseqs_blat`  
system time = 4m53.68s  
Pan-genome size = 6110    
Core-genome size = 4664      

I then ran Roary with the following command:  
`srun time roary -o roary_out -f . -cd 100 ../gffs/*gff -p 8`  
system time = 9m38.84s
Pan-genome size = 5932   
Core-genome size = 4459 
 
I also ran LS-BSR using CD-HIT and DIAMOND, which uses peptides on gene predictions (from Prodigal) instead of genomes, for a more appropriate comparison to the function of Roary:  
`time ls_bsr.py -d fastas/ -b diamond -c cd-hit -p 8 -x diamond_cdhit`  
system = 5m57.85s  
Pan-genome size = 6143  
Core-genome size = 4522  

For comparison, I also ran PIRATE and Panaroo on the same dataset:  
-For PIRATE, the command was:    
`PIRATE -t 8 -i ../gffs/`  
system = 12m41.77s  
Pan-genome size = 5761  
Core-genome size = 4521 (>90%)  

-For Panaroo, the command was:  
`panaroo -i ../gffs/*gff -t 8 -o .`  
system = 6m5.57s  
Pan-genome size = 4818   
Core-genome size = 4548  

**Thoughts on issue 2**  
Time comparisons are much closer than what was reported in the Roary manuscript. If using Diamond, a new addition to the pipeline, LS-BSR runs faster. If using mmseqs2 with blat, LS-BSR is significantly faster. Roary compares proteins, while LS-BSR uses can use both nucleotides and proteins, but protein searches using TBLASTN are much slower. When comparing time between pipelines, the up front time to run Prokka should be considered on genomes where the gff files are not already available. Time for annotation of coding regions after the pipeline, as is done as a post-pipeline method in LS-BSR, could also be considered in a direct time comparison. The point of this analysis was to demonstrate that the new implementation of LS-BSR is not significantly slower than Roary, and is typically faster.    

**Analysis 3 : A comparative analysis against a larger set of genomes**  
To test the ability/time to process a larger number of genomes, we downloaded all S. aureus genome assemblies from GenBank and filtered those out that failed several internal quality filters, leaving us with 2799 genomes (https://gist.github.com/jasonsahl/024fcc941fe940ff183b55b9dc1b8c5c). First they were analyzed with LS-BSR with the following command in LS-BSR:  
`time ls_bsr.py -d ../genomes/ -c cd-hit -b diamond -p 8 -x Sa_diamond_cdhit -z F`   
real	182m49.764s  
user	768m6.593s  
sys	16m25.607s  
Pan-genome size = 33153    
Core-genome size = 542    

For comparison, we also ran Roary, first by generating gff files, which took an average of 2.5m and a total time of 
6912m (115h). Roary was then run with the following command:  

`time roary -o roary_out -p 8 -f . -cd 100 ../gffs/*gff`  
real	849m44.227s  
user	2367m4.150s  
sys	127m54.015s  
Pan-genome size = 24697  
Core-genome size = 102  

Here, the pan-genome size is much larger using Roary. LS-BSR finished ~80% faster than Roary. The small strict core genome likely represents variable quality in some portion of the genome assemblies.  

**Conclusion**  
When choosing a method for comparative pan-genomes, there are differences between pipelines that need to be understood:      
1. LS-BSR provides BSR values and Roary provides presence/absence values. LS-BSR provides a user the flexibility to change thresholds when comparing genes between bacterial groups, while Roary output is perhaps more straightforward to interpret    
2. Since Roary uses GFF files, functional information for differences between genes is integrated into the output, which can be useful for making biological conclusions  
3. LS-BSR has integrated coding region prediction, which may not be as thorough as Prokka, but can result in less up front time requirements and still provide comparable results  
4. For diagnostics, the use of nucleotides may be more useful than proteins for finding differences between groups. For functional differences between groups, proteins are more useful. Single base deletions can cause large differences in proteins, but negligible differences in nucleotides  
5. Roary is highly dependent on annotation for pan-genomic comparisons. LS-BSR uses coding region prediction, but then aligns the region back against the entire genome to calculate the BSR. This ensures that differences in annotation are substantiated against the raw genome. This is one of the reasons that LS-BSR is much slower when using TBLASTN alignments.  However, LS-BSR can now use blastp and Diamond to compare peptides against gene predictions, which improves the speed, but may reduce the accuracy.  
6. LS-BSR can separately screen selected genes against assemblies to look at patterns of presence/absence, while Roary does all vs. all comparisons only.  

Overall, the current LS-BSR implementation is not slower than Roary and may be faster depending on the dataset analyzed.  Furthermore, the claim that Roary is more accurate than LS-BSR is not substantiated using recent software implementations; differences between one manufactured dataset appear to be based on the result of one event of clustering highly similar proteins.    

 









