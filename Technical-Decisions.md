This is a list of some of the tools we've chosen to use, and the rationale behind their selection

##### [bottle](http://bottlepy.org/docs/dev/index.html)
* web framework
* migrating to [Flask](@http://flask.pocoo.org/)

##### [peewee](@http://peewee.readthedocs.org/en/latest/) 
* object/relational mapping
* it’s been great!
* our data model is very simple, so we can't say how good peewee would be for larger, more complex data models

#### [paramiko](@http://www.paramiko.org/)
* ssl and sftp

#### [requests](@http://docs.python-requests.org/en/latest/)
* http requests between dtn

#### [sub](@https://github.com/basecamp/sub)
* command line interface
* a //very// light-weight framework, providing unity and cohesion to the usual pile of //ad hoc// scripts.
* provides working examples of [[@http://docs.activefolders.apiary.io/|API]] use.

#### GridFTP or Globus Online
##### GridFTP
* supports simple authentication methods, such as ssh keypairs

##### Globus Online
* ongoing cost

##### Decision:
We'll start with GridFTP, since it appears that it would be required even if we used Globus Online
