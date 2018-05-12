## 2017 strigolactone project sequencing process

1. Transfer data from local computer to staton server using ``scp``
2. Move all raw .gz file to raw_zip file using 

``for file in *; do echo $file; cd $file; mv * ../../raw_zip; cd ../; done``

3. Prepare files needed for mothur pipeline
  * strigolactone.file

    ```
    ```
  * silva reference
  * RDP most recent dataset for taxonomy

