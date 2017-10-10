1. **LS-BSR overclusters sequences**. When the Roary paper came out and reported differences between the size of the core genome between methods, I didn't think too much about it, as you will often see differences between methods on different datasets. However, I just reviewed a paper that made a blanket statement that Roary is more accurate than LS-BSR. This made me revisit the Roary paper and see how people may be coming to this conclusion. In Table 1, the results clearly show that the USEARCH method in LS-BSR seems to overcluster simulated genome datasets.

Without knowing which version of USEARCH was used, it's hard to reproduce these results. Also, LS-BSR has changed substantially since this test. However, I can test the most recent implementation of LS-BSR. I received the 12 simulated genomes in the Roary paper.  The following tests were performed with the following software versions:

USEARCH: v10.0.240_i86osx32
BLAT: v.36x2
VSEARCH: v2.5.0_macos_x86_64
CD-HIT: v4.6
BLAST+: 2.5.0+

I ran LS-BSR using all 3 clustering methods in conjunction with BLAT and TBLASTN. In all cases, the results were better than what was presented in the Roary paper, although the numbers didn't match exactly.

I also ran Roary (v 3.XX) with the following parameters:
roary -o roary_out -f . -cd 100 gffs/*gff -p 4

The time comparisons were similar:
LS-BSR: 0m27.572s
Roary: 0m26.742s





