# zfioriapp

Contains a CDS custom entity which generates a Fiori list of customer entity sets.

There is a link in the list to generate a ZIP file which can be uploaded as an ABAP BSP app,
suitable for making into a FLP catalog.

Now includes an ABAP report, ZMN_fiori, which creates a directory and some files on the desktop, which can then be uploaded using the /UI5/SAPUI5_REPOSITORY_LOAD program. 
It uses some templates help in the MIME repository inde /SAP/PUBLIC, which all start with zz_
