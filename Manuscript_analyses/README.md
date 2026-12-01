### Phase genotypes using BEAGLE
1. beagle.sh

### Impute low-coverage data
2. Pileups of bams: pileup.sh

4. Impute: impute.sh
	* For gelada, use leave-one-out reference files

5. Annotate with MAF from the reference panel
	* get_maf.sh
	* maf_annotate.sh

6. Merge files: merge_imputed.sh

7. Test concordance of imputed data against 'truth' VCF (i.e., the high-coverage VCF for a given sample): concord.sh

8. Population-level analyses using PCA and relatedness: pca_relatedness.sh
	* Do for both the reference and imputed data

9. Compare in silico RADseq to imputed data 
	* inSilico_RADseq.sh
	* downsample_VCFs.sh

10. Analyze concordance per coverage level: imputation_analysis.R
