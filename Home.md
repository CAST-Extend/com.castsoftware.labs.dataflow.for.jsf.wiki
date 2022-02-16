Welcome to the com.castsoftware.labs.dataflow.for.jsf wiki!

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
   - [Customization of SQL query](#Customization)
- [What results can you expect?](#expect)
  - [Dataflow quality rules enabled](#Dataflow) 
  - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release notes](#ReleaseNotes)

<a name="introduction"></a>
# Introduction 
This extension provides an automation for the creation of alternate input methods for applications using JSF as presentation layer.

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application uses **JSF v1.x or 2.x** as presentation layer, and you want to enable User Input Data Flow Security analyzer.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from **8.2.0** and above.        


<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 2.0 | CSS 3.0 | Oracle | Microsoft |
| -----------------------|:-------:|:-------:|:------:|:---------:|
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) |  ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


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

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **alternate_input_for_JSF_XYZ** has been loaded correctly  
around line 10 :       
2018-06-07 17:28:48,647 INFO  CastIL.Application **AddBlackbox Adding blackbox**  2018-06-22 22:38:17,983 INFO  SecurityAnalyzer.Processor LoadBlackboxesForApplication Load custom blackbox files     
2018-06-22 22:38:17,987 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\8.3\blackboxes\alternate_input_for_JSF_XYZ.blackbox.xml      
2018-06-22 22:38:17,997 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating alternate_input_for_JSF_XYZ**      
2018-06-07 17:28:48,713 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
...    

in other circumstance , the following message could also be found :
2018-06-07 15:12:52,755 DEBUG CastIL.Logger.LogWrapper DebugFormat **Adding document TOBE**    

2) Check in **ApplicationExtensions.log** that the extension processed correctly (no error) and that a decent number of methods have been defined as input.      

Typical successful log snippet as follow:     

 2018-06-22 00:15:46,947 	INFO	MODULMSG ; Body	Running plugin com.castsoftware.labs.dataflow.for.apache.struts...    
 2018-06-22 00:15:46,947 	INFO	MODULMSG ; Body	CAST BLACKBOX BUILDER 1.0 (Jun 2018)    
 2018-06-22 00:15:47,276 	INFO	MODULMSG ; Body    	********************************************************************************    
 2018-06-22 00:15:47,277 	INFO	MODULMSG ; Body	**Final summary : generated input blackboxes for 546 methods of 90 classes.**    
 2018-06-22 00:15:47,277 	INFO	MODULMSG ; Body     	********************************************************************************    
...    
 2018-06-22 00:15:47,388 	INFO	MODULMSG ; Body	Done running plugin com.castsoftware.labs.dataflow.for.apache.struts.    


Typical log with **no method defined as input**:   

 2018-06-22 13:21:55,200 	INFO	MODULMSG ; Body	Running plugin com.castsoftware.labs.dataflow.for.jsf...    
 2018-06-22 13:21:55,201 	INFO	MODULMSG ; Body	CAST BLACKBOX BUILDER 1.0 (Jun 2018)    
 2018-06-22 13:21:55,320 	INFO	MODULMSG ; Body    	********************************************************************************    
 2018-06-22 13:21:55,320 	INFO	MODULMSG ; Body	**Final summary : generated input blackboxes for 0 methods of 0 classes.**    
 2018-06-22 13:21:55,320 	INFO	MODULMSG ; Body    	 ********************************************************************************    
...     
 2018-06-22 13:21:55,361 	INFO	MODULMSG ; Body	Done running plugin     com.castsoftware.labs.dataflow.for.jsf.    

**This is a problem**, the application architecture need to be reviewed and the SQL query adapted to fetch some rows.    

<a name="Customization"></a>
## Customization of the SQL query

Depending on your JSF appplication, different pattern may be used.    
When the extension's default configuration does not define any alternate input method, it is necessary to find another SQL query.    
Then, to take it into account, just edit **sql_queries_for_jsf_alternate_input.py** module.
Use pgAdmin first to ensure the SQL request return rows.    

<a name="expect"></a>
# What results can you expect?

<a name="Dataflow"></a>
## Dataflow quality rules enabled

Flaw search will be enabled for JEE applications using JSF as presentation layer.    
Without alternate input definition, the search (starting from resource access) cannot reach a caller of a input method, and thus the scope of Dataflow quality rules will be zero or limited to other input patterns.   

Defining alternate input definition with this extension, will allow the Dataflow engine reach input methods.
The total for the 8 or 11 quality rules compute by Dataflow is "The number of methods calling user input methods". It will be populated thanks to this extension, provided the SQL query return rows.     

<a name="rules"></a>
## List of quality rules

none (this extension does not bring new QR, but it allow standard QRs computed by Dataflow to be accurate thanks to defined input methods).


<a name="KnownIssues"></a>
# Known issues

none   

<a name="Limitations"></a>
# Limitations and potential enhancements

- Provided SQL query does not filter on application id : to be used on triplet with a single application    
**- Support JSF 2.x only**    
- only one pattern of JSF implementation is addressed. Other patterns just need you to adapt the SQL query where clauses, the rest of the extension remains unchanged.
- Blackbox file is generated in **E:\Program Files\CAST\CAST\8.2\blackboxes folder**, which is valid for all applications running on the server. Generation in a custom extension blackbox, would be preferable (KO for now, see Jira SCRAIP-32754 and SCRAIP-32755).     
- limited testing / exposition to miscellaneous JSF patterns.    
- Implement a statistic check at after_snapshot extension point : identify the flaws found thanks to alternate input, versus the flaws found thanks to rest of input definition (predefined methods and on-the-fly blackboxing). This is a matter to check in dss_metric_results (TBC) which violations start with any of the generated input methods.  
- Detect AIP version and generate BB file in corresponding folder. (as of v2.1.2, it is coded for AIP 8.2...installed on  a specific folder on E: drive).  

<a name="ReleaseNotes"></a>
## Release Notes

## Version 2.1.0 Release Notes
* Initial release
* SQL to be be adapted - not ready to be used OoTB
*  Target folder / filename for generated blackbox.xml file to be adapted

## Version 2.1.1 Release Notes
* Specific for initial application.
* First working release

## Version 2.1.2 Release Notes
* Escape of XML forbidden characters. They are sometimes present in generic parameter type.
* Test seems KO... ?

## Version 2.1.3 Release Notes
* Escape of XML forbidden characters.
* Test KO

## Version 2.1.4 Release Notes
* Escape of XML forbidden characters **fixed**.
* Still hard-coded path for blackbox file folder.

## Version 2.1.6 Release Notes
* Exception management for FileNotFoundError
* Path for blackbox file folder: for 8.3.5+ blackbox is generated in subfolder of ByteCode folder.

## Version 2.1.7 Release Notes
* Upgrade of API level to 1.6.13   

## Version 2.2.0 Release Notes
* Future version
