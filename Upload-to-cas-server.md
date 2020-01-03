## Introduction

One of the common activities is to upload different contents to Viya Server. The [viyacaddy package](https://github.com/sassoftware/restaf/tree/gen2/packages/viyacaddy) is a cli for uploading

- sashdat files
- sas7bdat files
- csv
- astore files
- datastep code to a model table
- ds2 code to a model table.

## Install

Install the cli with the following command

```script
npm install -g @sassoftware/viyacaddy
```

## Executing the cli

Issue the following command to start the application.

Create an env file with some name(ex: caddy.env) of the following form:

```
AUTHFLOW=password
CLIENTID= < your password flow clientid >
CLIENTSECRET=< your client secret >
VIYA_SERVER=< your viya server >

```
set RESTAFENV=caddy.env
npx @sassoftware/viyacaddy
```

## Currently supported commands

- help <cmd>  == display help on the console
- logon == user will be promoted for userid and password and authenticated with the server
- upload --file input-file --output output-file  == the input file is uploaded to cas with the specified output name. The form of the output table depends on the type of file being uploaded.


Examples

```script

upload --file mymodel.sas --output public.mymodel
upload --file cooldata.sas7bdat --output public.cooldata
upload --file cars.csv --output casuser.cars1
upload --file irismodel.astore --output models.irismodel
upload --file irismode.ds2 --output public.irismodel
upload --file sales.sashdat --output public.sales

```

## Batch mode
The cmds are read from a cmdfile and executed in parallel. The cmd file is a text file with one command per line.
For an example see [this](https://github.com/sassoftware/restaf/blob/gen2/packages/viyacaddy/cmdList.txt)

To execute in batch mode issue the following command

```
npx @sassoftware/viyacaddy --file your-cmd-file