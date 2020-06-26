# N8n in-app docs

* We want to improve the "linking" between n8n and the docs. 
* So displaying them information about related docs for nodes and credentials. 
* The design is not 100% ready yet but can inform you once everything is spec'd out and ready. 

# Max Execution time

* Something more in the core with some additional UI changes would be max-execution time. 
* We want to make it possible that people can define how long a workflow is allowed to run max. 
* It should be able to be defined globally via env-variable but overwritable via settings on a per worfklow basis. 
* There should be a "fixed" max value (which can also be set via env-variable that can not be overwritten, 
* If the fixed one is set to 5 minutes it can only be set in workflow settings to for example 3 minutes but not to 6 minutes).