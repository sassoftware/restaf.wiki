# Table of Contents
   ....  Under construction...
* restaf
   - [Introduction][restafintroduction]
   - [Background][restafbackground]
   - [Authentication][authenticationnotes]
   - [Current document][maindoc]
   - [Useful configuration tips][usefultips]
   - [Tips for React Applications][reacttips]
   - [Lazy Programmer's Guide to Developing SAS Viya Applications][lazy]
        - [Quick Start Tool for Building SAS Viya Applications][quickStart]
* restaflib

   - [Introduction][restaflibIntroduction]

 
   - Examples:
       - Cas Server
           - [Executing a Cas Action][casActionRune]
           - [Scripting Cas Server with casl][caslrune]
       - Compute Server
           - [Scripting SAS server using compute Service][computeserver]
       - Scoring with MAS
          - [Scoring models deployed to MAS][masscore]
      - Scoring with CAS
          - [Scoring models deployed to CAS][casscore]
      - Utility
          - [Browsing a cas table][castablebrowser]

   - CAS Related Functions
       - [casSetup: Create a CAS session][casSetup]
       - [CasActionRun: Run a single CAS action][casActionRun]
       - [CaslRun: Execute casl on CAS server][caslRun]
       - [caslScore: Score a model in CAS server][caslScore]
       - [casFetchData: Browse CAS Tables][casFetchData]
   
   - MAS Related Functions
       - [masSetup: Setup for scoring in MAS][masSetup]
       - [masDescribe: Retrieve input values for a step][masDescribe]
       - [masRun: Score a model in MAS][masRun]

   - Compute Server Related Functions
      - [computeSetup: Create a compute server session][computeSetup]
      - [computeRun: Run a compute job][computeRun]
      - [computeResults: Retrieve log, listing, ods or list of output tables][computeResults]
      - [computeFetchData: Retrieve data from output tables][computeFetchData]

   - Reports Related Functions
      - [findReport: Get the uri for a specific report][findReport]
      - [getReportImage: Get an image of a specific report][getReportImage]


* Interactive CLI
   - [Import and Export to Viya][uploadtocasserver]
   - [Managing clientids][registerclients]

* Special Topic
    - [Configure AWS Viya Quick Start for Serverless functions][configurequickstart]
    * [Developing apps to run in VA's DDC][vaddc]

[maindoc]: https://github.com/sassoftware/restaf/wiki/restaf---Building-Applications-with-SAS-REST-API-made-simple
[restafintroduction]: https://github.com/sassoftware/restaf/wiki/restaf-Introduction
[restafbackground]: https://github.com/sassoftware/restaf/wiki/restaf-Background
[authenticationnotes]: https://github.com/sassoftware/restaf/wiki/authentication

[casActionRune]: https://github.com/sassoftware/restaf/wiki/Executing-a-cas-action
[caslrune]: https://github.com/sassoftware/restaf/wiki/Scripting-on-the-Cas-Server
[computeserver]: https://github.com/sassoftware/restaf/wiki/Compute-Service-made-easy
[masscore]: https://github.com/sassoftware/restaf/wiki/Scoring-with-MAS
[casscore]: https://github.com/sassoftware/restaf/wiki/Scoring-in-the-Cas-Server
[castablebrowser]: https://github.com/sassoftware/restaf/wiki/Browsing-a-Cas-Table
[uploadtocasserver]: https://github.com/sassoftware/restaf/wiki/import-export
[configurequickstart]: https://github.com/sassoftware/restaf/wiki/Configuring-SAS-Viya-AWS-Quick-Start-for-serverless-functions
[registerclients]: https://github.com/sassoftware/restaf/wiki/Managing-clientids

[restaflibIntroduction]: https://github.com/sassoftware/restaf/wiki/restaflib-introduction
[casSetup]: https://github.com/sassoftware/restaf/wiki/casSetup
[casActionRun]: https://github.com/sassoftware/restaf/wiki/casActionRun
[caslRun]: https://github.com/sassoftware/restaf/wiki/caslRun
[caslScore]: https://github.com/sassoftware/restaf/wiki/caslScore
[casFetchData]: https://github.com/sassoftware/restaf/wiki/casFetchData

[masSetup]: https://github.com/sassoftware/restaf/wiki/masSetup
[masDescribe]: https://github.com/sassoftware/restaf/wiki/masDescribe
[masRun]: https://github.com/sassoftware/restaf/wiki/masRun

[computeSetup]: https://github.com/sassoftware/restaf/wiki/computeSetup
[computeRun]: https://github.com/sassoftware/restaf/wiki/computeRun
[computeResults]: https://github.com/sassoftware/restaf/wiki/computeSetup
[computeFetchData]: https://github.com/sassoftware/restaf/wiki/computeFetchData

[findReport]: https://github.com/sassoftware/restaf/wiki/findReport
[getReportImage]: https://github.com/sassoftware/restaf/wiki/getReportImage
[getReportUri]: https://github.com/sassoftware/restaf/wiki/getReportUri

[usefultips]: https://github.com/sassoftware/restaf/wiki/usefulTips
[reacttips]: https://github.com/sassoftware/restaf/wiki/reactTips
[vaddc]: https://github.com/sassoftware/restaf/wiki/vaddc
[lazy]: https://github.com/sassoftware/restaf/wiki/lazyProgrammer
[quickStart]: https://github.com/sassoftware/restaf/wiki/quickStart