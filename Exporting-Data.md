	curl -o 1-tempates.xml http://127.0.0.1:5984/lms-data-2147-new/_design/lms/_list/xml4_template/processed_courses?include_docs=True
	curl -o 2-offerings.xml http://127.0.0.1:5984/lms-data-2147-new/_design/lms/_list/xml4_offering/processed_courses?include_docs=True
	curl -o 3-sections.xml http://127.0.0.1:5984/lms-data-2147-new/_design/lms/_list/xml4_section/processed_courses?include_docs=True
	curl -o 4-users.xml 'http://127.0.0.1:5984/lms-data-2147-new/_design/lms/_list/xml4_user/processed_people?group=True&group_level=1'
	curl -o 5-enrollments.xml http://127.0.0.1:5984/lms-data-2147-new/_design/lms/_list/xml4_enrollment/processed_memberships