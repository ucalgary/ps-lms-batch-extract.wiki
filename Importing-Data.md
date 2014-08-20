The `ps2couch` python script reads IMS Enterprise data (including D2L XML4 data) and writes them to a CouchDB database. The script requires four arguments.

	file      path to file with data to import
	element   name of the elements that will become documents in the database
	type      name for the type of data that each element represents
	db        name of the environment variable containing the database URL

## Example invocations

	export LMS_DATA_DB_URL="http://127.0.0.1:5984/lms-data"
	ps2couch /Users/king/D2L_EXTRACT_FALL_D2L2147MEMBERSHIP.XML membership member LMS_DATA_DB
	ps2couch /Users/king/D2L_EXTRACT_FALL_D2L2147GROUP.XML group course LMS_DATA_DB
	ps2couch /Users/king/D2L_EXTRACT_FALL_D2L2147PEOPLE.XML person person LMS_DATA_DB