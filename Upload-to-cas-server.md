## Introduction

One of the common activities is to upload different contents to Viya Server. The [viyacaddy package](https://github.com/sassoftware/restaf/tree/gen2/packages/viyacaddy) is a cli for uploading

- sashdat files
- sas7bdat files
- csv
- astore files
- datastep code to a model table
- ds2 code to a model table.

This code is a good example of using SAS Viya REST API with restaf.

This cli is useful:
  1. To prime your new Viya server with data and models.
  2. To update data as part of some process flow.
  3. Many users extract the scoring code from their development server and load it into another Viya Server - this use-case was the original motivation for this application. 

## Install

Install the cli with the following command

```script
npm install -g @sassoftware/viyacaddy
```

This installs the cli as a global command.

## Configuration

Create an env file with some name(ex: caddy.env) of the following form:

```
AUTHFLOW=password
CLIENTID= < your password flow clientid >
CLIENTSECRET=< your client secret >
VIYA_SERVER=< your viya server >

```

---
## Interactive mode
---
Issue the following commands to start the application

```
set RESTAFENV=caddy.env
npx @sassoftware/viyacaddy
```
or you can also do the following:

``` 
npx @sassoftware/viyacaddy --env caddy.env
```
This will start an interactive session where you can issue commands. Use the exit command to end the session.

Use the logon command to connect to your Viya Server.

```
logon
```

You will be prompted for your userid and password.
Once you are logged on you can issue the commands discussed below.

## Currently supported commands

- help <cmd>  == display help on the console
- logon == user will be promoted for userid and password and authenticated with the server
- upload --file input-file --output output-file  == the input file is uploaded to cas with the specified output name. The form of the output table depends on the type(extension) of file being uploaded.


Examples

```script

upload --file mymodel.sas --output public.mymodel
upload --file cooldata.sas7bdat --output public.cooldata
upload --file cars.csv --output casuser.cars1
upload --file irismodel.astore --output models.irismodel
upload --file irismode.ds2 --output public.irismodel
upload --file sales.sashdat --output public.sales

```


### Note on output based on file type

- sasb7dat,sashdat,csv -- sashdat file 
- astore -- sashdata file (schema: _index_ , _state_)
- sas, ds2 -- sashdat - "model" table that can be executed with datastep.runCodeTable and ds2.runModel actions.(schema: modelName, dataStepsrc|ds2Src)
- casl -- Expect support soon

Data points:
  - All names are lower-cased
  - The tables are saved and not loaded into memory. This should be done by the application using these tables

## Batch mode

This mode is useful when you want to run these commands as part of some batch process.
The cmds are read from a cmdfile and executed in parallel. The cmd file is a text file with one command per line.
For an example see [this](https://github.com/sassoftware/restaf/blob/gen2/packages/viyacaddy/cmdList.txt)

To execute in batch mode issue the following command

```
npx @sassoftware/viyacaddy --file your-cmd-file --env <your env file>
```