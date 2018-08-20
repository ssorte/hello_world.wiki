= JMeter user manual:

== Create a Test plan: 
     a. Rename it
     b. Add HTTP Cookie Manager
     c. Add HTTP Cache Manager
     d. Add HTTP Request defaults
         i. Add in Web Server Protocol
         ii. Server Name or IP
=== Add a Thread Group
         i. Name it, example: Get Login page
        ii. Add a HTTP Request
              1. Select a method of HTTP Request, e.g.: GET
              2. Add path (i.e. URL of the page)
              3. Add a Response Assertion, just to verify if we are on the desired page
                      a. Select Patterns matching Rules as: Contains
                      b. Add a Pattern to test, usually copy paste a unique text on the page to test
                      c. Add a Listener: View Result tree
        iii. Add a new HTTP Request
              1. Name it, example: Login process into data entry portal
              2. Set path for the same
              3. Check in: Use Multipart/form-data for POST (if the page consists of a form to be filled)
              4. Now enter Parameters on the form to be filled
                     a. Utf8 – always checked
                     b.	Authentication token – fetched from previous HTTP Request
                              i. Syntax: ${variable name used in Regular Expression Extractor}
                     c.	Enter data entry email
                     d.	Enter data entry password
                     e.	Enter remember me also since it a part of that form
              5. Fill in correct values
              6. Add a Listener: View Result Tree
              7. Add a Response Assertion, just to validate the tests
              8. To fetch authentication token:
                      a. Add a Regular Expression extractor in the above HTTP Request
                               i. Give a Name of credit variable (which is then used while filling values in 
                                  authentication token in parameters section)
                              ii. Enter a regular Expression: which can be copied from header section of HTML response of 
                                  the page to be referred
                             iii. Enter the Template as $1$, since we are extracting a single batch
