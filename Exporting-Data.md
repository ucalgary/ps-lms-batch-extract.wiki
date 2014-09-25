Generating data exports for use by the Desire2Learn Holding Tank or Ares is accomplished through CouchDB list functions and views. They can be invoked with a HTTP client with URLs specifying the list function name, the view, and any optional view parameters.

## Desire2Learn XML4 Data

The Desire2Learn Holding Tank expects five files covering templates, offerings, sections, users and enrollments. The following are example requests using cURL to CouchDB that will generate these five files.

	export DB_LIST="http://127.0.0.1:5984/lms-data/_design/lms/_list"
	curl -o 1-tempates.xml "$DB_LIST"/xml4_template/processed_courses?include_docs=True
	curl -o 2-offerings.xml "$DB_LIST"/xml4_offering/processed_courses?include_docs=True
	curl -o 3-sections.xml "$DB_LIST"/xml4_section/processed_courses?include_docs=True
	curl -o 4-users.xml "$DB_LIST""/xml4_user/processed_people?group=True&group_level=1"
	curl -o 5-enrollments.xml "$DB_LIST"/xml4_enrollment/processed_memberships

## Ares

Ares expects three files covering courses, course members, users. The following are example requests using cURL to CouchDB that will generate these three files.

	export DB_LIST="http://127.0.0.1:5984/lms-data/_design/lms/_list"
	curl -o courses.txt "$DB_LIST"/ares_courses/processed_courses?include_docs=True
	curl -o courseusers.txt "$DB_LIST"/ares_courseusers/processed_memberships
	curl -o users.txt "$DB_LIST""/ares_users/processed_people?group=True&group_level=1"
