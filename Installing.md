## Step 1. Install CouchDB and Kanso

Visit [Apache CouchDB](http://couchdb.apache.org/#download) and [Kanso](http://kan.so/install) for instructions on installing CouchDB and Kanso, respectively.

CouchDB is used to hold data from PeopleSoft and Destiny One, and transforms the data for use by Desire2Learn and Ares. The transforms are written as CouchDB views and lists. They are loaded from the repository into CouchDB design documents using Kanso.

## Step 2. Create a database and load the design documents

Create a database in CouchDB. This can be done using [Futon](http://docs.couchdb.org/en/latest/intro/futon.html), or by sending a HTTP request like the following.

	curl -X PUT http://127.0.0.1:5984/lms-data

Once the database is created, use Kanso to push the design document into the database

	cd {repository_path}/couchdb/lms
	kanso install
	kanso push http://127.0.0.1:5984/lms-data

## Step 3. Install the pslms Python module

Install the Python scripts. 

	cd {repository_path}/python/pslms
	python setup.py install