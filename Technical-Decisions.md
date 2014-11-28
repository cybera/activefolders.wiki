This is a list of some of the tools we've chosen to use, and the rationale behind their selection

#### [bottle](http://bottlepy.org/docs/dev/index.html)
* web framework
* migrating to [Flask](@http://flask.pocoo.org/)

#### [peewee](@http://peewee.readthedocs.org/en/latest/) 
* object/relational mapping
* it’s been great!
* our data model is very simple, so we can't say how good peewee would be for larger, more complex data models

#### [paramiko](@http://www.paramiko.org/)
* ssl and sftp

#### [requests](@http://docs.python-requests.org/en/latest/)
* http requests between dtn

#### [sub](@https://github.com/basecamp/sub)
* command line interface
* a _very_ light-weight framework, providing unity and cohesion to the usual pile of _ad hoc_ scripts.
* provides working examples of [[@http://docs.activefolders.apiary.io/|API]] use.

#### GridFTP or Globus Online
##### GridFTP
* supports simple authentication methods, such as ssh keypairs

##### Globus Online
* ongoing cost

##### Decision:
We'll start with GridFTP, since it appears that it would be required even if we used Globus Online

### Deployment Automation
Chef is the default choice, but chef server or chef-solo?
#### Chef Server
* allows use of node metadata
* easy to deploy new nodes
* easy to deploy recipes and update nodes
* becomes a project asset to maintain
* where to host the server?
* easy to set up

#### Chef-Solo
* possibly the easiest first step
* can't search nodes
* still need a way to get recipes on the nodes
** any reason not to use git clone?
#### Decision
* We'll use chef-solo until we need the features of chef-server

### Python
#### Decision:
* While we haven't identified any requirement that eliminates python 2.x, we will use python 3 for the sake of future-proofing

### Operating System
#### Decision
We will start with Ubuntu 13.10, and move to 14.04 LTS when it becomes available. Python 3 is commonly available in Ubuntu 12.10 and later.

### Client-Facing API
The use of Seafile (or any other file synchronisation tool) makes the development of a desktop-to-dtn service unnecessary, and therefore makes the development of a client-facing programming interface unnecessary. Nevertheless, the ability to interact with Active Folders programmatically will bring additional utility to the platform, and thus remains a desirable goal
#### Decision:
We will build the client-facing programming interface.

