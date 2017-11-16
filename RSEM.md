runRSEM_batch.py

Run an entire folder of either trimmed/cleaned samples through RSEM against a static or strain specific index.  
```  
Usage: runRSEM_batch.py inputPath indexPath indexFile numProcessors  
  
 Options:  
  --version             show program's version number and exit  
  -h, --help            show this help message and exit  
  -a, --input-sample-dir  
                        When set input is assumed to be in  
                        /path/sample/unmapped.end1.fq etc.  default assumes  
                        /path/sample.fq  
  --rsem-time           pass rsem the --time parameter  
  --rsem-seedLen=RSEMSEEDLEN  
                        pass rsem the --seed-length parameter and value  
  --rsem-seed=RSEMSEED  pass rsem the --seed parameter and value  
  --rsem-bowtie2        pass rsem the --bowtie2 parameters
  --rsem-noBam          pass rsem the --no-bam-ouput parameter
  --rsem-fwProb=RSEMFWPROB
                        pass rsem the --forward-prob parameter and value
  -P, --paired          pass rsem the --paired-end parameter and look for
                        paired end files to pass appropriate paired end files
                        to rsem
  -U, --unpaired        pass rsem appropriate unpaired files/parameters
  -d SAMPLEDELIM, --delim=SAMPLEDELIM
                        A delimiter to detect the end of the sample label,
                        default is _L00 to parse everything before the lane as
                        the sample name.
  --pair-prefix=PAIRPREFIX
                        A prefix before the paired label part of the file name
                        for paired reads, defaults to _R and assumes _R1 -
                        first read and _R2 is second read
  -o OUTPUT, --output=OUTPUT
                        The output folder.  Output will go to a folder with
                        the extracted Sample Name in this location.
  -i INSUFFIX, --input-suffix=INSUFFIX
                        The suffix to look for in the inpute files.  ex .fq.gz
                        or .fastq
  -s, --index-ssg       When set the begining of the filename is expected to
                        denote strain.  The strain will be parsed and used to
                        align to a strain specific genome.
```