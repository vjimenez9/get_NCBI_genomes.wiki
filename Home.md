Welcome to the get_NCBI_genomes wiki!

This script allows you to find how many versions of a genome are available at NCBI, if you exist as a version of type "Complete Genome" or there are only versions of type "assembly"

You can search for a organism name  or GI (accesion_id) or taxaid or subspecies.  

You can restrict the search only completely sequenced genomes or request all available versions

Este programa verifica la fecha del archivo archivo   ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/assembly_summary_refseq.txt  y si no es la de hoy, la descarga
   En este archivo busca el accesion_id, taxid, organism name o intraespecific name de interes.  
   
   Si la opcion --result all  es declarada,  se reportan todos los registros que cumplen con los parametros de entradas introducidos en el punto anterior
   si no,  solo se despliega la referencia(s) con  refse_category igual a "reference genome",  con un nivel de ensamblado de "Complete Genome"  y una liberacion ti
po Major
        
   La opcion --only_show : despliga los resulados en pantalla
   La opcion -- execute  ejecuta via ftp la descarga de los genomas
   
   Si no se expecifica la opcion --file_type,  se descaga tanto el fna  como el gff     
   por default,  los genomas se descargan en el path X,  a menos que se indique lo contrario con la opcion:  --output_path
