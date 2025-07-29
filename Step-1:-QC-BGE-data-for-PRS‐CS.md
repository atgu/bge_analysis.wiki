Using the scripts found [here](https://github.com/atgu/bge_analysis/tree/main/tutorials), we can perform variant and sample-level QC on the BGE genotypes to prepare them for input into PRS-CS. 

The first step is to use the Python/Hail code provided in the [jupyter notebook](https://github.com/atgu/bge_analysis/blob/main/tutorials/PRS_QC-Uganda.ipynb) to read in the .bgen files and the manifest file which contains sample-level information like age, sex, phenotype, and cohort. 

This notebook was run using [hailctl dataproc](https://hail.is/docs/0.2/cloud/google_cloud.html) with the following commands:

To start a cluster

`hailctl dataproc start cluster-name --master-machine-type n1-highmem-16 --worker-machine-type n1-highmem-16 --num-workers 4 --max-idle=8h --requester-pays-allow-all --big-executors --no-off-heap-memory --region us-central1 --network broad-allow`

Open the notebook with 

`hailctl dataproc connect cluster-name notebook --zone=us-central1-c`

Then after finishing using the notebook, make sure to stop the cluster with

`hailctl dataproc stop cluster-name --region=us-central1`
 
On Terra, we provide a list of duplicate samples as suggestions for removal from the full NeuroGAP dataset, as well as a [KING](https://www.kingrelatedness.com/manual.shtml)-formatted kinship table including up to second degree relatives which already has the duplicates pre-removed. Another KING-formatted kinship table of just the duplicate samples is also provided, with additional columns for whether those pairs of samples have mismatched phenotype information. We suggest removing these samples as well and provide code to do so in the notebook. We then use the full KING-table with the Hail `hl.maximal_independent_set()` function to remove as few related individuals as possible. 

Regarding variant QC, after removing related and duplicate samples, we remove any SNPs with minor allele count < 20, and then set sample/variant pairs with genotype probability < 1.0 as missing. This step is optional but has been shown to increase quality of the data while dropping minimal numbers of SNPs. 

We subset variants to the `rsids_1kg_hm3_afr.txt` list of SNPs which is provided by the PRS-CS developers, since these are the SNPs for which we have properly formatted LD reference panels. 

Finally, we create plink-formatted sex and phenotype information files using the samples that passed QC and the information provided in the manifest file, then export the QC'ed genotype data to plink-format. 

The entire script should take no less than an hour to run. 
