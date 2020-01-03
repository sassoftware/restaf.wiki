<h2> Introduction </h2>
 
In this section I discuss how to use restaflib methods to program for a typical use case of compute service. The  compute service API covers many different uses. The simplest and most common use case is to run a SAS job and view the ODS output, log, listing and browse the generated tables 

<h2> Methods </h2>

<h3> computeSetup </h3>
This method creates a compute service session. 
<h4> Syntax </h4>
<pre>
let session = await restaflib.computeSetup(store, contextName);
</pre>

The parameters are:
<ul>
<li> store       - restaf store object </li>
<li> contextName - (optional) If not specified the first context in the list will be used </li>
</ul>

<h3> computeRun </h3>
This method executes the specified code on the server
<pre>
let computeSummary = await restaflib.computeRun(store, session, src, macros)
</pre>

The parameters are:
<ul>
<li> store   - restaf store object </li>
<li> session - The session object obtained thru the computeSetup method </li>
<li> src     - A string containing the source code to be executed. </li>
<li> macros  - (optional) A javascript object that is sent to the server as macros. For example if this object is {lib: 'sasuser', data: 'mydata'} the following macros are prepended to the source code
<pre>
  %let lib=sasuser; 
  %let data=mydata;
</pre>
</ul>

The result from the computeRun method are used to retrieve specific results using the following methods.

<h3> computeResults </h3>
This method is used to get the ods output, log, listing and the list of tables.
<h4> Syntax </h4>
<pre>
 let result = await restaflib.computeResults(store, computeSummary, type)
</pre>

The parameters are:
<ul>
<li> store - The restaf store </li>
<li> computeSummary - The output from restaflib.computeRun </li>
<li> type - A string with one of the following values ods|log|listing|tables. Based on this option different results are returned </li>
</ul>

The results based on the value of type are:
<ul>
<li> ods - This will return a string that has the ODS output. This html can be passed to some component for display </li>
<li> log - This will return all the log for this particular job. The content is an array of objects that follows the media type for [loglines]<https://developer.sas.com/apis/rest/Compute/#tocSlogline>
<a href="https://developer.sas.com/apis/rest/Compute/#tocSlogline" rel="noopener noreferrer" target="_blank"> log lines </a>
<li> listing - This will return all the listings for this particular job. This has the same format as the log </li>

<li> tables - This returns an array with the names of the tables returned by the job. Use this name to retrieve the actual records using the restaflib.computeFetchData method described below </li>

</ul>

<h3> computeFetchData </h3>

Use this method to page thru the records of the tables returned by the computeRun method. This method takes advantage of the standard scrolling rels and links.

<h4>Syntax </h4>

<pre>
let result = await restaflib.computeFetchData(store, computeSummary, tablename, direction);
</pre>
The parameters are:
<ul> 
<li> store - restaf store </li>
<li> computeSummary - the output from restaflib.computeRun </li>
<li> tablename - the name of the table returned (see computeResults method above). </li>
<li> direction - a string to indicate which direction to scroll and get records. If not specified the first set of records are returned. The valid values of this parameter depend on what was returned in the scrollOptions field of the result see below</li>
</ul>

The result from the computeFetchData has the following schema
<pre>
{
  rows: An array of data rows - and each data row is an array of values for that row,
  columns: The standard<a href="https://developer.sas.com/apis/rest/Compute/#tocScolumn" rel="noopener noreferrer" target="_blank"> schema for the columns</a>
 scrollOptions: An array of strings with possible values for the next scroll. These usually are one or more of the following values: first, next, prev, last. Use this to move through the data set.
} 
</pre>

<h3> Sample code </h3>
<pre>
async function test_computeRun () {
  
  let computeSession = await computeSetup(store);

  /* prep input */
  let macros = {maxRows: 500};
  let src =  `ods html style=barrettsblue;
  data work.dtemp1;
      array x{10};  
      do j = 1 to &maxRows;  
        do i = 1 to 10;  
          x{i} = i * 10;  
          end;  
       output;  
       put _ALL_;  
      end;  
      run;  
      proc print;run;  
      ods html close;`;
  

  // Run the SAS job
  let computeSummary = await restaflib.computeRun(store, computeSession, src,  macros);

  // Get log, listing, ods and list of tables
  let log = await restaflib.computeResults(store, computeSummary, 'log');
  let list = await restaflib.computeResults(store, computeSummary, 'listing');
  let ods = await restaflib.computeResults(store, computeSummary, 'ods');
  let tables = await restaflib.computeResults(store, computeSummary, 'tables');

  // Scroll thru one of the tables
  let data = await restaflib.computeFetchData(store,computeSummary, 'DTEMP1');
  console.log(data.columns);
  console.log(`First row in set: ${data.rows[0]}`);
  console.log(`Last row in set: ${data.rows[data.rows.length-1]}`);
  console.log(`Pagination links: ${data.scrollOptions}`);
  console.log('\n');
  
  do {
    data = await restaflib.computeFetchData(store,computeSummary, 'DTEMP1', 'next');
    if (data !== null) {
     // print.object(computeSummary.tables['DTEMP1'].current.raw('data', 'results','links'), 'pagination links');
      console.log(`First row in set: ${data.rows[0]}`);
      console.log(`Last row in set: ${data.rows[data.rows.length-1]}`);
      console.log(`Pagination links: ${data.scrollOptions}`);
      console.log('\n');
    }
  } while (data != null);

  // Now scroll backwards to the top

  do {
    data = await restaflib.computeFetchData(store,computeSummary, 'DTEMP1', 'prev');
    if (data !== null) {
      console.log(data.rows[0]);
      console.log(JSON.stringify(data.scrollOptions, null,4));
    }
  } while (data != null);

// Delete session
  await store.apiCall(computeSession.links('delete'));
}
</pre>

<h3> Notes </h3>

The methods discussed in this blog relies on the<a href="http://github.com/sassoftware/restaf" rel="noopener noreferrer" target="_blank"> restaf</a> library.
If you want to do more complicated operations with compute service using restaf please see the documentation
on restaf. 

<h3> Appendix - setting up restaflib </h3>
<h4> Web application</h4>

Include the following two script tags.
<pre>
    &ltscript src="https://unpkg.com/@sassoftware/restaf/dist/restaf.min.js"&gt&lt/script&gt
    &ltscript src="https://unpkg.com/@sassoftware/restaflib/dist/restaflib.min.js"&gt&lt/script&gt
</pre>

Two globals restaf and restaflib will be available for use in your script tags.

<h4>Nodejs application</h4>
Install restaf and restaflib using the following command

<pre>
    npm install @sassoftware/restaf @sassoftware/restaflib
</pre>

