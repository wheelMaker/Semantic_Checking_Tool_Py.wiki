# Description

Below content is formatted in 

    RequirementID----Requirement short description

    * Sub detail backlog

structure. GCS is the abbr. for Google Coding Style. -T means this is a temporary requirement.

# Requirements
### GCS-1	Exception rules

    * Good format: raise MyException('Error message')
    * Good format: raise MyException 
    * Bad format, two-argument: raise MyException, 'Error message'
    * Bad format, string-based exception: raise 'Error message'
    * Base exception of a module should be called ""Error"": 
        class Error(Exception):
            pass
    * Never use catch-all except: statement, or catch Exception or StandardError
    * Use the finally clause to execute code whether or not an exception is raised in the try block
    * When capturing an exception, use as rather than a comma
### GCS-2	Variables that are declared at the module level are not welcome.

### GCS-3       Multiple for clauses for filter expressions are not permitted.

### GCS-4	Default iterator rules

    * Good format to dict: 
        for key in adict
        if key not in adict
        for k, v in dict.iteritems()
        ...
    * Bad format to dict: 
        for key in adict.keys()
        if not adict.has_key(key):
        ...
    * Good format to list:
        ...
    * Bad format to list:
        ...
    * Good format to file:
        for line in afile:
        ...
    * Bad format to file:
        for line in afile.readlines():
        ...

### GCS-5	lambda function rule

    * If the code inside the lambda function is any longer than 60–80 chars, it's probably better to define it as a
      regular (nested) function.