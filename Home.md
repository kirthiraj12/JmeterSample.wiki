Welcome to the JmeterSample wiki!

Jmeter overview

why Jmeter 

features of Jmeter 

Jmeter vs other tools like load runner 

best practices of Jmeter 

•During execution avoiding using memory intensive listeners like Assertion Results, View Results Tree, View Results Table.
•To avoid space constraints remove Debug samplers after debugging phase.
•Test for Command line/Non GUI mode instead of GUI to reduce memory footprint.
•Calculate thread memory foot print and system resources/hardware before executing test.
•Mark the checkbox option for error only in generating data during test for listeners.
•Try to use fewer Assertions to achieve the result.
•Use CSV file type in CSV Data Set Config element for parameterization.
•For custom summary reports, results should be saved in xml and not in CSV.
•If in case of “outofmemory” issue try to use JVM_ARGS in jmeter.bat files to make more memory available to JMeter during execution.
•Use ${__machineName()}_My Threadgroup name for naming thread groups for distributed testing.
•For the script to be more dynamic use JavaScript function where applicable instead of static numbers.•For example: In Unix timestamps use ${__javaScript(new Date().getTime();)}

•Avoid Xpath query if possible as it builds DOM tree so it consumes CPU and memory, prefer Regular Expression extractor for HTML content.
