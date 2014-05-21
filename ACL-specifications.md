# Koya Acl Specifications

Koya Model Objects ACL are defaultly defined as follow 

* Company are standard Share site
* Spaces don't inherit default acl
* Dossiers don't inherit acl


## Read only User element sharing : clients default sharing

When user shares element (only dossier in current version 0.4) to other user (called Consumer), The consumer gains 'SiteConsumer' role as he can access to the company.
He can't access to all company spaces and dossiers because of standard configuration.
His authority is added to the shared dossier and all Spaces in parent hierarchy so he can only access the shared dossier as a read only User.

 




