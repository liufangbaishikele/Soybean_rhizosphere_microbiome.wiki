## 2017 strigolactone project sequencing process

#### Transfer data from local computer to staton server using ``scp``
#### Move all raw .gz file to raw_zip file using 

``for file in *; do echo $file; cd $file; mv * ../../raw_zip; cd ../; done``

#### Create strigolactone.file
