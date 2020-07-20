# N8n in-app docs

> Pending spec by maintainers!

* We want to improve the "linking" between n8n and the docs. 
* So displaying them information about related docs for nodes and credentials. 
* The design is not 100% ready yet but can inform you once everything is spec'd out and ready. 

# ~~Max Execution time~~

> [Done already](https://github.com/n8n-io/n8n/pull/755)

* Something more in the core with some additional UI changes would be max-execution time. 
* We want to make it possible that people can define how long a workflow is allowed to run max. 
* It should be able to be defined globally via env-variable but overwritable via settings on a per worfklow basis. 
* There should be a "fixed" max value (which can also be set via env-variable that can not be overwritten, 
* If the fixed one is set to 5 minutes it can only be set in workflow settings to for example 3 minutes but not to 6 minutes).

# ~~Auto-formatting~~

> n8n will hire a pro to fork and adjust Prettier

* Set up a formatter to take care of formatting details for us. Prettier is 99% there but multiline arrays are forcibly collapsed, so that needs to be fixed. Explore ESLint. (n8n uses the deprecated TSLint) ESLint is a linter, not a formatter, but maybe it can be set up to autoformat in VSCode. See [issue](https://github.com/MLH-Fellowship/n8n/issues/37).

# Generic error handling

> Pending review by maintainers

* Get Ralph's proposal for generic error handling approved by n8n team. See [issue](https://github.com/MLH-Fellowship/n8n/issues/6).

# Testing framework for nodes

* As in title.

# Node generator

> [Work in progress](https://github.com/ivov/nodemaker)