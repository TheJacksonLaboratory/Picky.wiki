We use the following procedure to process data from Oxford Nanopore sequencing.

### Step 1 : Fastq File Generation
Reads from ONT .fast5 are converted to .FASTQ format using [poretools](https://github.com/arq5x/poretools). We choose to generate the "pass" and "fail" reads into separate individual .fastq file.

```
export RUN=2016-08-24-R9-WTD-R009
poretools fastq -q pass > "${RUN}.pass.fastq"
poretools fastq -q fail > "${RUN}.fail.fastq"
```


### Step 2 : Human Friendly Read ID instead of Read UUID
To facilitate visualization of read information in IGV browser, we re-assigned Read UUID with a [human friendly read id](Human-Friendly-Read-ID) and group the reads accordingly into four different files, namely <OPREFIX>.2D.fastq, <OPREFIX>.2Dsupport.fastq, <OPREFIX>.1D.fastq, and <OPREFIX>.strange.fastq.

The four separate files allow one to focus the analysis on 2D reads, the template and complement reads generated the 2D consensus reads (2Dsupport), all the 1D reads and finally any remaining reads that do not fall into the earlier groups. The last category (i.e. strange) file is generally empty these days, although there used to be a handful of reads in the earlier days.

```
export EXPERIMENT=WTD09
export RUN=2016-08-24-R9-WTD-R009
perl hashFastq.pl -pfile ${RUN}.pass.fastq -ffile ${RUN}.fail.fastq -oprefix ${EXPERIMENT}

# alternatively, to analyze pass read downstream only
perl hashFastq.pl -pfile ${RUN}.pass.fastq -oprefix ${EXPERIMENT}.Pass

# or to analyze only fail read downstream
perl hashFastq.pl -ffile ${RUN}.fail.fastq -oprefix ${EXPERIMENT}.Pass

```

### Step 3 : Read alignments
[LAST](http://last.cbrc.jp/) is used to generate the possible read alignments against a reference genome. Picky selectRep then sieves through the read alignments (.maf file) to pick the best representative alignment. 

```
export RUNTYPE=WTD09.2D.subset
last-755/src/lastal -r1 -q1 -a0 -b2 -Q1 -P4 hg19.lastdb ${RUNTYPE}.fastq \
  1>${RUNTYPE}.v755.hg19.maf 2>${RUNTYPE}.v755.hg19.log
cat ${RUNTYPE}.v755.hg19.maf \
  | ./picky.pl selectRep --thread 4 --preload 6 \
    1>${RUNTYPE}.v755.hg19.selectRep.align 2>${RUNTYPE}.v755.hg19.selectRep.log
```
This will save the last output in WTD09.2D.subset.v755.hg19.maf which allows one to inspect the possible alignments. However, the .maf file could be very gigantic. Picky will process the .maf data to generate the selected alignments in a condensed text format written to WTD09.2D.subset.v755.hg19.selectRep.align.

To reduce the storage requirement, it is advisable to stream last output directly to picky as follow.

```
last-755/src/lastal -r1 -q1 -a0 -b2 -Q1 -P4 \
  hg19.lastdb\${RUNTYPE}.fastq 2>${RUNTYPE}.v755.hg19.log \
  | ./picky.pl selectRep --thread 4 --preload 10 \
    1>${RUNTYPE}.v755.hg19.selectRep.align 2>${RUNTYPE}.v755.hg19.selectRep.log
```

### Step 4 : SVs Calling
Finally, the selected alignments for read are processed to identify harbored structural variants.
```
cat ${RUNTYPE}.v755.hg19.selectRep.align \
  | ./picky.pl callSV \
    --oprefix ${RUNTYPE}.v755.hg19.selectRep \
    --fastq ${RUNTYPE}.fastq \
    --genome hg19.fa --removehomopolymerdeletion \
    --exclude=chrY --exclude=chrM \
    --sam 2>${RUNTYPE}.v755.hg19.callSV.log
```
Each structural variants are classified into the respectively files; namely deletion (.DEL.xls), insertion (.INS.ls), indel (.INDEL.xls), inversion (.INV.xls), translocation (.TTLC.xls), tandem duplication junction (.TDSR.xls), and tandem duplication complete read (.TDC.xls). Read not harboring any structural variant is recorded in .NONE.xls. Each aligned read fragment is recorded in .xls file.

To exclude structural variant deletion that could be possibly an artifact from under-calling of bases in homopolymer region, please use the option "--removehomopolymerdeletion". It is necessary to provide the genome sequences (.FASTA file) used to construct the lastdb.

If you are only interested in getting the list of structural variants and NOT the sam file, you may omit the "--sam" option.

Sometime, we may not be interested in SV identified on specific chromosomes. You may use the "--exclude" option. For instance, to exclude structural variant identified on mitochrondria, use the option "--exclude=chrM".
