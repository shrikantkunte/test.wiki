* Generate testing framework "ePBRN_ETL_TestFramework.R" by using "RabbitInAHat".
    * launch "RabbitInAHat" 
      ```
      java -jar RabbitInAHat.jar                                                                       
      ```
    * Open ETL spec by option under file tab 
    * Generate ETL Test Framework (ePBRN_ETL_TestFramework.R) by option under file tab.
* Create "test_name_insert.R" to insert test data into source db. Run "test_name_insert.R" script which will generate insert SQL script and inserts data into source tables by executing insert SQL script (insert.sql)
    * Ex. - For testing location_id in CARE_SITE table, the strusture of 'care_site_location_id_insert.R' will be
        * Import Test Framework
        ```
        source(here("path to testing framework","ePBRN_ETL_TestFramework.R"))
        ```
        * Create connection to source database
         ```
         connectionDetails <- createConnectionDetails(dbms = "sql server", server = "52.65.134.112", schema = "GPE_FF_WOL_PRACTICE_DATA_TEST_NOV_2017_REPORTS.dbo", user = "username", password = "password")
      
        connection <- connect(connectionDetails)
         ```
        * Declare test name
        ```
        declareTest(5, "TEST - CARE_SITE ->  LOCATION_ID")
        ```
        Here test number = 5, test name = "CARE_SITE ->  LOCATION_ID"
        * Values to add in source db 
        ```
        add_DB_BestPractice_1_8_locations(grhanite_site= 'first_care_site', locationname='sqtr', address1='down street', address2='a2 appartment', city = 'pune', postcode= '3322')
        ```
         * Generate insert SQL script
         ```
         insertSql <- generateInsertSql()
         write(insertSql, "path\\insert.sql")
         ```

        * Executing SQL script
         ```
         executeSql(connection, paste(insertSql, collapse = "\n"))
         ````
        * Close database connection
         ```
         disconnect(connection)
         ```
    -  Running insert R script (care_site_location_id_insert.R) - 
        ```
        R CMD BATCH care_site_location_id_insert.R
        ```
    - After running R script a log file 'care_site_location_id_insert.Rout' will generate.
* Now run the ETL process which will transform the data in "source test schema" to CDM data in "cdm test schema".
* Create "test_name_test.R" to compare expected value and actual value present in CDM table. Run "test_name_test.R" scripts which will generate test SQL script and executes this test SQL script (test.sql) to run the test case against the "cdm test schema". The test SQL will create a table called "test_results"  in "cdm test schema",  and populate it with the results of the tests. (If the table already exists it will first be dropped)
    *  Ex. - Structure of 'care_site_location_id_test.R' will
       * Import Test Framework
        ```
        source(here("path to testing framework","ePBRN_ETL_TestFramework.R"))
        ```
        * Create database connections
            * Connection to staging database 
           ```
             staging_schema_connection_details <- createConnectionDetails(dbms = "sql server", server = "52.65.134.112", schema = "ePBRN_STAGING_TEST_NOV_2017.etl_input", user = "userbname", password = "password")
         
            staging_schema_connection <- connect(staging_schema_connection_details)
            ```
      
            * Connection to CDM database
            ```
            cdm_datanabase_connection_details <- createConnectionDetails(dbms = "sql server", server = "52.65.134.112", schema = "ePBRN_OMOP_CDM53_TEST_NOV_2017.dbo", user = "username", password = "password")
        
            cdm_database_connection <- connect(cdm_datanabase_connection_details)
            ```
         
        * Declare test name
        ```
        declareTest(5, "TEST - CARE_SITE ->  LOCATION_ID")
        ```
        Here test number = 5, test name = "CARE_SITE ->  LOCATION_ID"
        
        * Get the loaction_id for given source data from lOCATION table. This will be expected value of location_id
        ```
        location_id <- querySql(staging_schema_connection,"SELECT LOCATION_ID [ ] FROM ePBRN_STAGING_TEST_NOV_2017.dbo.stage_location where address1='down street' and address2='sqtr_a2 appartment' and city = 'pune'and postcode= '3322' ")
        ```
        * Compare expected value vs actual value 
        ```
        expect_care_site(location_id = location_id, care_site_name = 'first_care_site' )
        ```
        * Generate test SQL script
         ```
         testSql <- generateTestSql()
         write(insertSql, "path\\test.sql")
         ```
         - Executing SQL script 
         ```
        executeSql(cdm_database_connection, paste(testSql, collapse = "\n"))
         ````
         - Extract the result of test from tets_results table
         ```
         querySql(cdm_database_connection, "SELECT * FROM test_results")
        ```
         - Close database connections
         ```
         disconnect(staging_schema_connection)
         disconnect(cdm_database_connection)
         ```
    -  Running test R script (care_site_location_id_test.R) - 
        ```
        R CMD BATCH care_site_location_id_test.R
        ```
  - After running R script a log file 'care_site_location_id_test.Rout' will generate.        
  

*  To run all unit tests at once -
     * All insert_scripts (test_name_insert.R) are combined in “InsertScriptGenerator.R” and all tets_scripts (test_name_test.R) are combined in “testScriptGenerator.R”.
     * Steps for testing will be  -  Run “InsertScriptGenerator.R” -> ETL process -> Run “testScriptGenerator.R”