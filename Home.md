### Overview

DISCVR is a web-based system designed to help individual labs manage and utilize the data they create. It is a series of modules that extend [LabKey Server](https://labkey.org/), a robust open-source platform designed to manage scientific data with a large and active user base. The objective of DISCVR is to provide additional features tailored specifically to research labs, beyond what is available through a standard LabKey Server.  

This project is closely linked to [DISCVR-Seq](https://github.com/bbimber/discvr-seq/wiki), which is a sub-project aimed at next-generation sequencing.

### What Does DISCVR Do?
DISCVR makes it easy for individual labs to create and adapt a website to manage their data. It allows labs to leverage the power of a database to store and find information. It builds on many years of experience trying to produce a system that works within the culture and constraints of an academic lab. DISCVR is designed to produce benefit for the lab while recognizing that no lab has the time or resources to spend hours cataloging information.

### Is This An Electronic Lab Notebook?
Not really, but it is similar. The lab notebook is fundamental to data management of academic labs, and we have no intention of replacing this. Nonetheless, there are some enormous limitations in the ability of a handwritten notebook to store and represent the information collected by a lab. Every lab generates files (images, sequence data, flow cytometry, etc.) that cannot be stored in a notebook. A significant amount of scientific data and analyses end up in an excel file, which also is rarely represented well on paper. A stack of paper notebooks is not terribly searchable (compare a stack of journals to PubMed). Our goal is to address the reality of modern scientific data.

### Then What Is It?
There are two pieces to DISCVR. The system provides a simple way to organize and upload the files you create. It provides web-based access and full-text searching of many file types, including excel and word. This alone may not seem like a dramatic difference over the status quo in your lab, but it does centrally store all files, providing better search capabilities than common alternatives such as a network file share or external hard drives. This allows any lab to store and manage all data they generate, no matter what type of research you perform.

One of the major benefits to a database is the ability to work with large amounts of information. A considerable amount of data end up in a excel files. While excel is an incredibly powerful and flexible tool, it has limits. Even if your lab performs a given assay over and over again, there is a good chance these data exist fragmented across lots of excel files on different computers. Your lab may also keep excel files to track reagents like antibodies and DNA oligos or a listing of freezer samples. DISCVR allows you to upload these tables and interact with them through the website. This provides a central, web-based portal to access and manage these data, along with all the benefits of a true database.

### Why Should A PI Want This For The Lab?
While there is no award for exquisitely managed data, there are two key benefits to your lab. The first is simple efficiency. Your staff can readily find information, meaning they can spend their time on more productive efforts. Academic labs typically have high staff turnover, and this helps prevent information from being lost when someone moves on to a different position. It makes you faster at what you are already doing.

Second, effectively managing data can add capabilities. There may be interesting insight to be gained from connecting data between different experiments. If these data are spread across countless excel files, the effort required to find and consolidate these datasets is probably prohibitive. Managing these data in a system like DISCVR lowers the activation energy required to look at your data in different ways.

### Why Should A Lab Member Use It?
I was lucky enough to complete my Ph.D. in a lab where data management was built into the culture (these modules draw heavily from ideas taken from from the O'Connor lab). I quickly saw that this was going to save a lot of time, and was genuinely different than other labs where I had worked. As a member of a lab, effectively using systems like DISCVR can help you be more efficient. If you have multiple people working on a project, or if you manage other lab members, even the most basic centralized organization of data can help.

### How Do I Get Started?
[Please read these instructions to begin](https://github.com/bbimber/discvr/wiki/Getting-Started)

### How Does DISCVR Relate to LabKey Server?
LabKey Server is an open-source platform designed to manage scientific data. It is used by a large and diverse set of research groups, both large and small. The core of LabKey is built by professional software developers, and has enterprise level security and data-sharing capabilities. DISCVR consists of modules that extend LabKey. Our goal is to leverage the features of LabKey Server, and to professionally augment them where appropriate. New versions of DISCVR are released in conjunction with LabKey Server releases.  DISCVR is open-source, and has regular automated software testing.

### About The Author
Ben Bimber received his Ph.D. from the University of Wisconsin where he studied the genetics of host/viral interactions. The ideas in DISCVR borrow heavily from systems originally created in the O'Connor Laboratory. Since graduation, Ben worked for LabKey Software as a software developer, and is currently a Staff Scientist at Oregon Health & Science University.