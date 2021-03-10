# What is Solr Core Creator?

It is a simple cmd tool to create multiple solr cores based on your template.
This Program will copy the folder "core_template_index" with its content to your chosen destination and based on CoreNames it will create multiple copies to match the passed core names
* Destination copies will be named: **[PassedCoreName]_index**
* Also it will change the name attribute inside the file "core.properties" to **[PassedCoreName]_index**

***

