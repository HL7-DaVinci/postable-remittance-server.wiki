# Overview
Posting remittance service is built with Springboot framework and can be easily deployed locally.
It's using Postgres 16 for a running service and using h2 in-memory database for unit and integration tests.

You can follow step by step [instructions](https://github.com/HL7-DaVinci/postable-remittance-server#local-setup) and bring up postable remittance service locally.
It has initial data seed defined by flyway db framework and additional data for different use cases can be loaded into your local Postgres DB by following the steps below.

# Running Service

To run service, follow steps outlined in [Getting started](https://github.com/HL7-DaVinci/postable-remittance-server?tab=readme-ov-file#getting-started). 
Depending on the method you choose, you'll either do a build [locally](https://github.com/HL7-DaVinci/postable-remittance-server/tree/develop?tab=readme-ov-file#running-local-build) or bring the service image from the [Foundry](https://github.com/HL7-DaVinci/postable-remittance-server/tree/develop?tab=readme-ov-file#running-with-foundry-docker-compose-image). 
When you run service, it will create postable_remittance schema along with tables in the postgres database. 


## Local data
We created an excel file to help us generate insert statement to populate DB. If you want to add additional data you can add them to excel file in their corresponding tables which will generate "insert" statements[test-data.xlsx](https://github.com/HL7-DaVinci/postable-remittance-server/blob/develop/test-data/test-data.xlsx). 
Once you have generated `insert` statements, you can copy them into a sql file under src/main/resources/db/seeds/ directory with additional queries and restart the service. 