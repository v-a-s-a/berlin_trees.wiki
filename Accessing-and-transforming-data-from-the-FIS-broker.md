Starting with the excellent advice of @moklick:  

https://github.com/moklick/howto-fisbroker. 

Navigate to the FIS-broker page:  
https://fbinter.stadt-berlin.de/fb/index.jsp. 

Under the Datenbereitstellung category, select first the link with text, "zum Downloaddienst Anlagenbäume (WFS)". 

Enter the EPSG SRS (note, these data are served in EPSG:25833) and bounding box information into the WFS 2.0 client in QGIS. Enter an absurd query limit (e.g. 1000000). I believe there are only ~600k trees between the Anlange- and Straßenbäume.

After the download is complete. Select the layer, right click and select "Save As".

Repeat the above with the link: "zum Downloaddienst Straßenbäume (WFS)". Then you will have data on the street trees.


