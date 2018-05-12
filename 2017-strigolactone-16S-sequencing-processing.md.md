## 2017 strigolactone project sequencing process

1. Transfer data from local computer to staton server using ``scp``
2. Move all raw .gz file to raw_zip file using 

``for file in *; do echo $file; cd $file; mv * ../../raw_zip; cd ../; done``

3. Prepare files needed for mothur pipeline
  * strigolactone.file

    ```
    ls -hl *R1_001.fastq.gz | awk '{print $9}' > R1_list
    ls -hl *R2_001.fastq.gz | awk '{print $9}' > R2_list
    sed 's/\(^.*\)_.*_L001_R1_001.fastq.gz/\1/' R1_list > sample_ID
    paste -d "\t" sampleID R1_list R2_list > strigolactone.file
     
    ```
  * silva reference
  * RDP most recent dataset for taxonomy

