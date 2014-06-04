# Koya Security Coding Rules

Alfresco provides all needed mechanisms to secure nodes. Koya services are designed to use this by respecting simple coding rules : 

* Alfresco injected services are defaulty secured ones (ie Upper case version of Service Bean).
* When process needs to gain higher rights : runAs method is used.