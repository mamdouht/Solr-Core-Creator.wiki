# What is Solr Core Creator?

It is a simple cmd tool to create multiple solr cores based on your template.
This Program will copy the folder "core_template_index" with its content to your chosen destination and based on CoreNames it will create multiple copies to match the passed core names
* Destination copies will be named: **[PassedCoreName]_index**
* Also it will change the name attribute inside the file "core.properties" to **[PassedCoreName]_index**

***

# Parameters:

### 1- CoreNames:
**[Required]**
Pass the names of the core separated with comma "**,**" (Space not allowed in name)
### 2- [Destination]:
**[Optional]**
Pass the destination path, if not passed the default value is current directory

***

# Template: 

### 1-"core_template_index"
**[Required Folder]**
Program will always look for this folder in the same directory.
you can add your files or modify the values inside it
### 2-"core.properties"
**[Required file]**
you can change the content of this file but you must keep the
name=name_placeholder_index
The program will always look for it and replace its value with the new core name

***

# EX:

### CMD
SolrCoreCreator.exe **-CoreNames** core1,core2 **-Destination** "D:\DestenationPath"
### Powershell
./SolrCoreCreator.exe **-CoreNames** core1,core2 **-Destination** "D:\DestenationPath"

### hope this will save you some time ;)