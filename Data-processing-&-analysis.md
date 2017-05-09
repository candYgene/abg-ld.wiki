* Download the [Pig QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/SS/download?file=gbpSS_10.2) data in [GFF3](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md) format. This data set is part of a larger collection of trait mappings in animals called [Animal QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/index). For detailed description of the data set (metadata) visit [this](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/pig-QTLdb-data-description) page.

Example lines in this GFF file:
<pre>
Chr.1	Animal QTLdb	Meat_and_Carcass_Association	155977038	156168386	.	.	.	QTL_ID=10628;Name=Backfat at tenth rib;Abbrev=10RIBBFT;PUBMED_ID=12807784;trait_ID=7;trait=Backfat at tenth rib;FlankMarkers;VTO_name=subcutaneous adipose thickness;CMO_name=back fat thickness, 10th rib;Map_Type=Linkage;Model=Mendelian;peak_cM=76;Significance=Significant;P-value=<0.0001;Additive_Effect=0.06;gene_ID=397359;gene_IDsrc=NCBIgene
Chr.1	Animal QTLdb	Reproduction_Association	21576258	21576298	.	.	.	QTL_ID=31297;Name=Teat number;Abbrev=TNUM;PUBMED_ID=25104247;trait_ID=167;trait=Teat number;breed=large white,pietrain,Landrace;FlankMarkers=rs80866387;VTO_name=nipple quantity;CMO_name=teat number;Map_Type=Genome;Model=Mendelian;Test_Base=-;peak_cM=10.40;Significance=Significant;P-value=<0.05;gene_ID=100625610;gene_IDsrc=NCBIgene
</pre>

See the corresponding [QTL](http://www.animalgenome.org/cgi-bin/QTLdb/SS/qdetails?QTL_ID=10628&submit=go) entry in the pigQTLdb. Note: The QTL symbol _10RIBBFT_ in this entry corresponds to Gene symbol _10RIBBFT_ in the NCBI's Gene database entry (Gene ID: [100529885](http://www.ncbi.nlm.nih.gov/gene/?term=100529885)); however, the GFF line above does not contain a reference to this gene but rather to Gene ID: [397359](http://www.ncbi.nlm.nih.gov/gene/?term=397359), which refers to a candidate gene [_MC4R_](http://www.ncbi.nlm.nih.gov/gene/?term=397359) for this QTL entry. So, the question is where does the _10RIBBFT_ gene come from (e.g. user input)?

The _attributes_ field (9th column) of the GFF file contains cross-references a.o. to [Livestock Product Trait Ontology](https://bioportal.bioontology.org/ontologies/LPT) (LPT, [issue #15](https://github.com/DTL-FAIRData/ODEX4all-UseCases/issues/15)), [Vertebrate Trait Ontology](http://obofoundry.org/ontology/vt.html) (VT, [issue #16](https://github.com/DTL-FAIRData/ODEX4all-UseCases/issues/16)) and [Clinical Measurement Ontology](http://obofoundry.org/ontology/cmo.html) (CMO, [issue #17](https://github.com/DTL-FAIRData/ODEX4all-UseCases/issues/17)). Unfortunately, LPT/VT/CMO IDs (part of URIs) are not provided along the human-readable names so one needs to add/reconcile these. Most of the GFF lines contain reference to pig breed(s) (a comma-separated list), which can be mapped to [Livestock Breed Ontology](https://bioportal.bioontology.org/ontologies/LBO) (LBO). 

Note: When using the [Animal QTLdb API](http://www.animalgenome.org/QTLdb/API/) the GFF line returned for this [QTL](http://www.animalgenome.org/cgi-bin/QTLdb/SS/qdetails?QTL_ID=10628&submit=go) differs from the GFF file ([issue #8](https://github.com/DTL-FAIRData/ODEX4all-UseCases/issues/8)):

`curl "www.animalgenome.org/cgi-bin/QTLdb/API/ifetch?q=10628&s=pig&m=GFF"`

<pre>
...
Chr1	Animal QTLdb	Association	155977038	156168386	.	qtlID=10628;name=Backfat at tenth rib;symbl=10RIBBFT;linkageMap=(76);flankMarkers=,,,,;pubmedID=12807784;traitClass=Meat_and_Carcass;vt=VT:1000135;lpt=;cmo=CMO:0000433
...
</pre>

There are 289 QTLs associated with terms `teat number` and/or `nipple quantity` and are found across 19 out of 20 chromosomes:

<pre>
     #N #chr
     56 7
     51 8
     23 1
     20 12
     19 4
     18 3
     17 6
     14 2
     11 16
     11 15
     11 10
     10 5
      6 11
      5 17
      5 14
      4 9
      4 18
      3 13
      1 X
</pre>

The trait is referred in 22 publications (see PUBMED_IDs in the _attributes_ field of the GFF file).

`zcat qdwnld58435SMJG.txt.gz|grep nipple|perl -lne 'print "[PMID:$1](http://www.ncbi.nlm.nih.gov/pubmed/$1)" if /PUBMED_ID=(\d+)/'|sort -u`

[PMID:11048919](http://www.ncbi.nlm.nih.gov/pubmed/11048919)
[PMID:11167524](http://www.ncbi.nlm.nih.gov/pubmed/11167524)
[PMID:11263822](http://www.ncbi.nlm.nih.gov/pubmed/11263822)
[PMID:11583418](http://www.ncbi.nlm.nih.gov/pubmed/11583418)
[PMID:12606397](http://www.ncbi.nlm.nih.gov/pubmed/12606397)
[PMID:15537760](http://www.ncbi.nlm.nih.gov/pubmed/15537760)
[PMID:16100052](http://www.ncbi.nlm.nih.gov/pubmed/16100052)
[PMID:16293122](http://www.ncbi.nlm.nih.gov/pubmed/16293122)
[PMID:17032781](http://www.ncbi.nlm.nih.gov/pubmed/17032781)
[PMID:17498628](http://www.ncbi.nlm.nih.gov/pubmed/17498628)
[PMID:18219525](http://www.ncbi.nlm.nih.gov/pubmed/18219525)
[PMID:18651874](http://www.ncbi.nlm.nih.gov/pubmed/18651874)
[PMID:19226448](http://www.ncbi.nlm.nih.gov/pubmed/19226448)
[PMID:21108822](http://www.ncbi.nlm.nih.gov/pubmed/21108822)
[PMID:22443659](http://www.ncbi.nlm.nih.gov/pubmed/22443659)
[PMID:24456574](http://www.ncbi.nlm.nih.gov/pubmed/24456574)
[PMID:24981054*](http://www.ncbi.nlm.nih.gov/pubmed/24981054)
[PMID:25104247](http://www.ncbi.nlm.nih.gov/pubmed/25104247)
[PMID:25158056](http://www.ncbi.nlm.nih.gov/pubmed/25158056)
[PMID:25178368](http://www.ncbi.nlm.nih.gov/pubmed/25178368)
[PMID:26202474](http://www.ncbi.nlm.nih.gov/pubmed/26202474)
[PMID:26830357](http://www.ncbi.nlm.nih.gov/pubmed/26830357)

Note: PMID:24981054 includes suppl. tables in MS Excel files:
[list of genes in QTLs](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4092218/bin/12864_2013_6221_MOESM1_ESM.xlsx) (Ensembl gene IDs),
[QTL studies](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4092218/bin/12864_2013_6221_MOESM2_ESM.xlsx) (N=19 instead of 22!)

Note: Use of non-standard _feature types_ (keys) in the 3rd column (see DDBJ/ENA/GenBank [Feature Table Definition](http://www.insdc.org/) for  reference), namely

<pre>
 321 Meat_and_Carcass_QTL
  96 Meat_and_Carcass_eQTL
  73 Reproduction_QTL *
  60 Meat_and_Carcass_Association
  51 Production_QTL
  46 Health_QTL
  38 Exterior_QTL
  21 Health_Association
  15 Exterior_Association
  14 Production_Association
   9 Reproduction_Association *
</pre>

These features could be mapped to _misc_feature_ FT key. Feature types indicated with '*' are associated with the trait of interest.

* Data cleaning & transformation into [RDF](https://www.w3.org/TR/rdf11-concepts/) graph using [OpenRefine+RDF extension](http://openrefine.org/) and/or [Virtuoso R2RML processor](http://docs.openlinksw.com/virtuoso/r2rml/).

_The following sections are nice to know but not used further in the Virtuoso-based platform (deprecated)._

* Download pig (_Sus scrofa_, assembly Sscrofa10.2) genome annotation in GFF from the NCBI's Genome database.
There are two different download URLs for the GFFs. Alternatively, use genome annotations directly in RDF distribution from [Ensembl](ftp://ftp.ensembl.org/pub/current_rdf/sus_scrofa/). Note: How similar/different are these data sets?

Example lines in the GFF file [[1](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF_000003025.5_Sscrofa10.2/GCF_000003025.5_Sscrofa10.2_genomic.gff.gz),[2](ftp://ftp.ncbi.nlm.nih.gov/genomes/Sus_scrofa/GFF/ref_Sscrofa10.2_top_level.gff3.gz)]:
<pre>
NC_010443.4	RefSeq	region	1	315321322	.	+	.	ID=id0;Dbxref=taxon:9823;Name=1;breed=mixed;chromosome=1;gbkey=Src;genome=chromosome;mol_type=genomic DNA
NC_010443.4	Gnomon	gene	13708	21219	.	-	.	ID=gene0;Dbxref=GeneID:100620291;Name=LOC100620291;gbkey=Gene;gene=LOC100620291;gene_biotype=protein_coding;partial=true;start_range=.,13708
</pre>

* Transform this GFF file into RDF graph.

Feature types/counts in the GFF files ('*' indicates non-standard feature key; '!' indicates diff. counts):

`zcat GCF_000003025.5_Sscrofa10.2_genomic.gff.gz|grep -v '#'|cut -f 3|sort|uniq -c|sort -nr`

<pre>
564049 exon
456586 CDS
47405 mRNA
43266 cDNA_match (*)
39488 gene
16715 ncRNA
4583 region (*)
2044 transcript (*, a more specific term?)
 501 tRNA
 343 primary_transcript
 290 match (*)
  91 V_gene_segment (*, V_region?)
   9 C_gene_segment (*, C_region?)
   4 rRNA
   1 repeat_region
   1 D_loop (*, D-loop)
</pre>

In total 1175376 features.

`zcat ref_Sscrofa10.2_top_level.gff3.gz|grep -v '#'|cut -f 3|sort|uniq -c|sort -nr`

<pre>
563942 exon (!)
456477 CDS (!)
47405 mRNA
43266 cDNA_match
39488 gene
16715 ncRNA
4583 region
2044 transcript
 501 tRNA
 343 primary_transcript
 290 match
  91 V_gene_segment
   9 C_gene_segment
   4 rRNA
   1 repeat_region
   1 D_loop
</pre>

In total 1175160 features.

Note: The GFF files differ in the total numbers of features. This begs the question of which one to use (both NCBI genome build: Sscrofa10.2 and accession: GCF_000003025.5, annotation release ?/105) Moreover, none of these files contain _intron_ and _[five_prime|tree_prime]_UTR_ feature types.

* Download the pig genome annotations in RDF from [EnsEMBL](ftp://ftp.ensembl.org/pub/release-86/rdf/sus_scrofa/) (release 86).

Note: The numbers of [SO](http://www.sequenceontology.org/) feature types differ significantly from the GFF files above.
<pre><code>209609	exon
25511	mRNA
21607	protein_coding_gene
1092	snRNA
1092	snRNA_gene
958	pseudogene
877	miRNA
877	miRNA_gene
640	snoRNA_gene
640	snoRNA
618	processed_transcript
474	aberrant_processed_transcript
347	NMD_transcript_variant
229	processed_pseudogene
185	RNA
171	rRNA_gene
171	rRNA
47	lincRNA
35	lincRNA_gene
22	mt_gene
2	pseudogenic_transcript
2	C_gene_segment
</code></pre>