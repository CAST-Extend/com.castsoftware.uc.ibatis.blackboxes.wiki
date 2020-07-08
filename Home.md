Welcome to the com.castsoftware.uc.ibatis.blackboxes wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining several methods from iBATIS / MyBatis framework as target for the SQL injection flaw search, and also as readDatabase (for second order flaws (XSS and SQLi).    
This is a custom configuration for the Security Analyzer (based on data-flow technology). 
In will provide better results for the associated quality rules :    
* 7742 - Avoid SQL injection vulnerabilities    
* 8410 - Avoid cross-site scripting (persistent)    
* 8420 - Avoid second order SQL injection    
* 8490 - Avoid SQL injection vulnerabilities through API requests   (since 8.3.25) 

This comes in addition to the standard/traditional SQL Injection quality rule :  
* 1677000 - Avoid string interpolations to prevent SQL injections (MyBatis/iBatis)   

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application uses iBATIS or MyBatis to access the database, and when this access is based on the supported class / interface defined.       

How can one notice such a configuration is required ?
When a SQL access through iBATIS/MyBatis interface SQLSession is reported as not defined in Security Analyzer log :    

<copy log extract from methods without neither implementation nor definition>
   

List of supported libraries and classes (partial support) for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |
| -------------------------|:-------------------------------- |:------------------------ |
| iBATIS                   | org.apache.ibatis.session.SqlSession (partial)  | not yet                  |
| MyBatis                  | org.apache.ibatis.session.SqlSession (partial)  | not yet                  |


Upside (not yet supported) : 
1) methods of class `org.apache.ibatis.jdbc.SqlRunner`    
2) methods of generated Mapper classes. This needs :      
- either a dynamic definition of blackbox (after a SQL request in cdt_objects). Possible as custom (approx 100 lines of Python).          
- or a rule for the automatic (on-the-fly) blackboxing : **to be done by R&D**. Watch ticket [AIPCORE-2275](https://jira.castsoftware.com/browse/AIPCORE-2275).    
 




<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)    
You should define all methods encountered in the dataflow search, unless they will stop the search.    

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`ibatis_1.0.0`** (version will vary) has been loaded correctly as follow:              

2019-09-02 19:24:30,179 [1] INFO  Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.ms.enterprise.library.blackboxes.2.4.0\configuration\blackboxes\MS.Enterprise.Library.Data+Logger.blackbox.xml    
2019-09-02 19:24:30,180 [1] INFO  Validating ibatis_1.0.0    
2019-09-02 19:24:30,215 [1] WARN  A method overrides that existing method: [cast#lib]Database.write([cast#lib]!!0)    
...


2) Check that the search **!!!Process flaw 7 of 22: SQL injection & Second order SQL injection**.  has couple of entrypoints (the number of calls to sql execute target methods (selectList, SelectOne, insert, delete, ...). This is the number of flaw searches.     
 
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use iBATIS / MyBatis with SQLSession interface, or that the blackbox did not apply correctly.   

<a name="expect"></a>
# What results can you expect?

Flaw searches for following QRs will be enabled for JEE applications using iBATIS / MyBatis (and the supported interface / class of this extension):        
* 7742 - Avoid SQL injection vulnerabilities    
* 8410 - Avoid cross-site scripting (persistent)    (since 8.3.12)
* 8420 - Avoid second order SQL injection    (since 8.3.13)
* 8490 - Avoid SQL injection vulnerabilities through API requests   (since 8.3.25)

Starting from these newly defined targets, the searches will try to resolve the parameters and eventually find a tainted input (User input or Database.read), and thus report a flaw found.         

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements
  
- define more methods as SQL targets for org.apache.ibatis.session.SqlSession
- define same methods for [cast#lib]Database.read, to enable correctly the new QR "Avoid second order SQL injection". (QR new in AIP 8.2.13) 
- define SQL targets for iBATIS.Net      


## Release Notes

## Version 1.0.0 Release Notes
* Initial publication, after private tests of first target definition    
* Defines 5 target methods for SQL injection (Interface org.apache.ibatis.session.SqlSession)    

## Version 2.0.0 Release Notes
* future release, based on feedback of previous ones

