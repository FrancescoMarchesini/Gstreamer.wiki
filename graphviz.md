Genenerazione delle pipeline sotto forma di immagine

installare il pacchetto nel caso non fosse gia presente nel sistema
>sudo apt-get install graphviz

determinare dove fare il dump dei file di gstreamer in questo caso tmp
># export GST_DEBUG_DUMP_DOT_DIR=/tmp/

generare il file png dal dump di gstreamer
>dot -Tpng 0.00.24.846778049-gst-launch.PLAYING_PAUSED.dot > pipeline.png

visualizzare l'iimagine della propria pipeline :)
>$ eog pipeline.png

per una comprensione maggiore andare su questo link dal quale la documentazione è stata presa
https://developer.ridgerun.com/wiki/index.php/How_to_generate_a_Gstreamer_pipeline_diagram_(graph)