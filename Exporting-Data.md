	export DB_LIST="http://127.0.0.1:5984/lms-data/_design/lms/_list"
	curl -o 1-tempates.xml "$DB_LIST"/xml4_template/processed_courses?include_docs=True
	curl -o 2-offerings.xml "$DB_LIST"/xml4_offering/processed_courses?include_docs=True
	curl -o 3-sections.xml "$DB_LIST"/xml4_section/processed_courses?include_docs=True
	curl -o 4-users.xml "$DB_LIST""/xml4_user/processed_people?group=True&group_level=1"
	curl -o 5-enrollments.xml "$DB_LIST"/xml4_enrollment/processed_memberships