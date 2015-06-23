DISCVR is an extension to LabKey Server. To install and use DISCVR, follow these instructions:

1) You must first download and install LabKey Server. [Click here for instructions and the latest LabKey Server version](https://www.labkey.org/wiki/home/LabKey%20Server%20Documentation/page.view?name=installServerDemo).  

2) Once you have installed LabKey, you need to download the DISCVR modules. You must download the version of DISCVR that matches your LabKey Server's version. For example, if your LabKey Server is version 15.1, you must use the 15.1 version of DISCVR (see links below). Your server version is shown on the LabKey download page, or when running the installer. The links below will let you download either a ZIP or TAR file with the required modules.  Unzip these files and place them in the /modules folder of your LabKey Server installation (this will already have many other .module files in it).  On a windows machine it is typically installed in c:\Program Files\LabKey Server. The \modules folder should already contain a series of other files ending in '.module'. Place the DISCVR .module files in this folder and restart your LabKey Server.

| Module        | Description | Dependencies           | Download Link(s)  |
| ------------- |:-------------:| -----:|
| LDK.module      | This is the base module required by all others | | $1600 |
| laboratory.module      | This module is the primary module in DISCRV, and provides lab-oriented UI |       |   $12 |
| SequenceAnalysis.module | This is the primary module in DISCVR-Seq, used for management and analysis of sequence data |      |    $1 |
| jbrowse.module | Required for JBrowse integration      |    $1 |
| blast.module | Required for BLAST integration      |    $1 |
