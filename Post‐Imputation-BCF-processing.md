The output from GLIMPSE2 imputation is a phased BCF file. We filter this BCF to keep only variants with an INFO score of at least 0.8, both to ensure high quality of variants included in downstream analyses and to reduce file sizes. The filtering was performed per chromosome with the following [bcftools](https://samtools.github.io/bcftools/bcftools.html) command: 

`bcftools filter -e 'INFO/INFO<0.8' neurogap_final_merged_chr1.bcf -Oz -o neurogap_final_merged_chr1_INFO0.8.vcf.gz`

Then for optimal storage we decided to convert the BCF output to [BGEN](https://www.chg.ox.ac.uk/~gav/bgen_format/index.html). Since downstream QC and RSID annotation is preformed in [Hail](https://hail.is/docs/0.2/index.html), and Hail does not support phased BGEN files, we first unphased the INFO-filtered BCF with the following bcftools command, then converted to 8-bit BGEN files with the following [qctool](https://www.chg.ox.ac.uk/~gav/qctool_v2/) command: 

`bcftools +setGT neurogap_final_merged_chr1_INFO0.8.vcf.gz -Oz -o unphased_output_chr1.vcf.gz -- -t a -n u`

`qctool -g unphased_output_chr1.vcf.gz -og neurogap_final_merged_chr22_INFO0.8.bgen -bgen-bits 8`


Then, we import the unphased BGEN file in Hail using the import_bgen function, and perform further QC and annotate RSIDs, using the following python script: 


`import hail as hl`

`import pandas as pd`

`input_path = "gs://neurogap-bge-imputed-regional/glimpse2/bgen/INFO0.8_filtered_unphased/neurogap_final_merged_chr22_INFO0.8.bgen"`

`hl.index_bgen(input_path,reference_genome='GRCh38')`

`bgen = hl.import_bgen(input_path,entry_fields=['GT','GP'])`

`bgen = hl.variant_qc(bgen)`

`db = hl.experimental.DB(region='us-central1', cloud='gcp')`

`bgen_rsids = db.annotate_rows_db(bgen, 'dbSNP_rsid')`

`new_path =  "gs://neurogap-bge-imputed-regional/glimpse2/bgen/INFO0.8_filtered_unphased/neurogap_final_merged_chr22_INFO0.8_rsIDs.bgen"`

`hl.export_bgen(bgen_rsids,output=new_path,varid=(bgen_rsids['dbSNP_rsid'].rsid[0]))`


These are the final BGEN files that we use as a starting point for the PRS and GWAS analyses. If you are interested in using the unfiltered BCF output from GLIMPSE2, these files are also available on the Terra workspace. 

