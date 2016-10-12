# Installation advice

If like me you are unfamiliar with installing a package, especially into the ArcGIS environment then here are some more details:

1. Download the zip file and unzip to c:\temp or your preferred location
2. Make sure ArcMap or any python IDE is **CLOSED**.
3. Open the command line window in **ADMINISTRATIVE MODE**.
4. Make sure you are in the folder, so if you unzipped to c:\temp then type at prompt `cd C:\temp\arcpy_metadata-master\arcpy_metadata-master`
5. At the prompt type `C:\Python27\ArcGIS10.4\python.exe setup.py install`

Note the path to python is for an ArcGIS 10.4 install, so adjust that accordingly.

This will create an .egg file in the folder C:\Python27\ArcGIS10.4\Lib\site-packages which is some sort of zip file with everything in it (so not a folder) and python can see it.