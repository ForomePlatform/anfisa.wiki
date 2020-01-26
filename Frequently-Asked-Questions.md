## I applied a filter that selects variants, relevant to me. Now, how do I see only those variants that are in a specific sample (person)?
Select a specific sample from a drop-down list of samples
## How to look for variants that have damaging predictions?
There are many kinds of damaging predictions:
* LoF variants
* Splice altering variants
* In-silico predictions. Anfisa includes predictions by 
**SIFT 
**Polyphen 
**FATHMM 
**CADD 
**REVEL 
**Mutation Taster 
**Mutation Assessor
* Variants submitted to public databases. Anfisa includes data from ClinVar and HGMD

It is possible to construct individual filters based on predictions coming from a specific tool or database. 
It is also possible to use a predefined filter “Has_Damaging_Predictions” that combines multiple sources

## How to interpret in-silico predictions?
Anfisa includes the following in-silico predictions: SIFT, Polyphen, FATHMM, CADD, REVEL, Mutation Taster and Mutation Assessor. Detailed information is available at the [dbNSFP Documentation](https://brb.nci.nih.gov/seqtools/colexpanno.html#dbnsfp).

## What is the difference between PolyPhen HVAR and HDIV?
HumVar (HVAR) is PolyPhen-2 classifier trained on known human variation 
(disease mutations vs. common neutral variants).

HumDiv (HDIV) classifier is trained on a smaller number of select extreme effect 
disease mutations vs. divergence with close homologs (e.g. primates), which is 
supposed to consist of mostly neutral mutations.

Basic difference is that HDIV has higher sensitivity but lower specificity 
(higher false positive rate). HVAR is recommended for clinical analysis since 
it has lower false positive rate (but also somewhat lower sensitivity). You 
can find more details here:

[PolyPhen 2 Wiki](http://genetics.bwh.harvard.edu/pph2/dokuwiki/overview#prediction)

## How to use data from ClinVar?
Anfisa has several pieces of data from ClinVar that can be combined to obtain reliable information.
One option is to combine "Clinical Significance in ClinVar" with either "ClinVar Stars"
 (https://www.ncbi.nlm.nih.gov/clinvar/docs/details/) or more detailed "ClinVar Review Status".

Another is to use Clinical Significance by trusted submitters or to favor trusted submitters only when there are conflicting interpretations.
## Is there any way to filter out variants that have low coverage?  Some of these calls have very low/zero read depth for many of the samples, and I’d like to get rid of these. 
To filter on coverage, there are several options:
 
1. One can use FILTER=PASS condition from Call_Quality section.
1. One can create a custom condition based on "Minimum GQ for the family)", "Genotype Quality (GQ) for Proband"  and "Quality by Depth" (QD) from the same section. 
1. In rules, there is a “Quality-PASS” rule, that we have designed for [SEQaBOO project](http://seqaboo.bwh.harvard.edu/).
## Where I can find documentation about different Quality measures?
Please look at 
[GATK Tutorial](https://software.broadinstitute.org/gatk/documentation/article.php?id=6925)

## How to create a list of genes?
Named gene lists are created using an offline standalone utility. A user can create a gene list for a specifc workspace using Filter Panel in the nextGen Frontend.

## My variant has lower allele balance than another, should I trust this call? 
Let us take an example of a C>T change. Looking at the Quality table we can see that in one sample the allele balance is C:115,T:38, while in the other it is C:42,T:38. Is the first one a true call?

The important thing is to look at the genotype. In this case the genotype is given for the sample and variant in question. In this case it is “HET:C*/T”. That means that the caller has identified this locus as a true call in the given sample. If in doubt and bam files are available one can use IGV to look at the locus. In another sample, the allele balance is: “C:326,T:3” and the genotype is: “HOM_REF:C*/C*” which means that the caller did not make a call for that sample..

## The amino acid change (pPos) is shown as “p.E76K, p.E69K” for chr19:860766 G>A. What does it mean?
You have to look at the transcripts in this case. As you can see in the screenshot below, there are three matching transcripts, all three are canonical for CFD. Naturally the amino acid change is the same for all of them Glutamic acid to Lysine, but the position is different:
* ENST00000327726 ([Ensembl transcript](https://useast.ensembl.org/Homo_sapiens/Transcript/Summary?t=ENST00000327726))  gives position as 69 (that what was called before) and is reflected in the first element for the change: “p.E69K, p.E76K”.
* NM_001928.2 is a relatively old [RefSeq transcript](https://www.ncbi.nlm.nih.gov/nuccore/NM_001928.2)), giving the same position (and a newer version for some reason is not listed as canonical.
* NM_001317335.1  is another [RefSeq transcript](https://www.ncbi.nlm.nih.gov/nuccore/NM_001317335.1), also not the newest  and it gives position 76, which is what is listed in the second element of “p.E69K, p.E76K”. This variant is accompanied by the following note: Transcript Variant: This variant (2) uses an alternate in-frame splice site in the 5' coding region compared to variant 1. The encoded isoform (2) is shorter and contains a distinct predicted signal peptide compared to isoform 1. This isoform (2) may undergo  proteolytic processing similar to isoform 1.


