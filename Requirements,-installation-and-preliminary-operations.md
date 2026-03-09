- [Start the Docker container](#start-the-docker-container)
- [Generate the SSL Certificates](#generate-the-ssl-certificates)
- [Set up the smart contract](#set-up-the-smart-contract)

All the following steps have been tested with a machine equipped with a Linux (Ubuntu) operating system distribution. If you use another OS and face some issues, please do not hesitate to contact [edoardo.marangone@uniroma1.it](mailto:edoardo.marangone@uniroma1.it) for help. 

### Download and run the SPARTA GitHub Repository

Clone this repo on your computer with 
```terminal
edo@ubuntu-home:~$ git clone https://github.com/apwbs/SPARTA.git
```
Move to `SPARTA` as from now on that is the environment from which we operate:
```terminal
edo@ubuntu-home: cd SPARTA
```

## Set up the smart contract
### Download and launch Ganache
[Download Ganache](https://archive.trufflesuite.com/ganache/) in a directory of your choice (from now on, `$GANACHE_DIR`). The downloaded file is an app-image executable (e.g., `ganache-2.7.1-linux-x86_64.AppImage`; we will refer to it as `$GANACHE_FILE`). Open a new terminal and run the following: 
```terminal
edo@ubuntu-home:~$ cd $GANACHE_DIR && chmod a+x $GANACHE_FILE
``` 
At this stage, we can launch Ganache:
```terminal
edo@ubuntu-home:/GANACHE_DIR#:~$ ./$GANACHE_FILE
```
A new Ganache instance should be running now. 

### Deploy the smart contract locally on Ganache
Now click 'NEW WORKSPACE' and choose a name of your choice.

For this tutorial, you can initiate Ganache in two ways:

1) **Simplified start-up**: go to the 'ACCOUNTS & KEYS' section and enter the Mnemonic `web solution image miss whip bundle genius thumb foot expand peanut crack`. In this way, you will not have to perform a cumbersome step of copying and pasting addresses and private keys afterwards.

2) **Standard start-up**: start Ganache without setting any options. Further copy-and-paste steps for addresses and private keys will be required afterwards.

Finally click on 'START' in the top right-hand corner to launch Ganache. Keep the Ganache console and its GUI open for the upcoming steps.

The following commands should work without any issues, but if you encounter some IP address or PORT problems, copy the IP of the RPC SERVER, the PORT NUMBER and the NETWORK ID variables (you can see them in the top header of the window, e.g., `127.0.0.1` in `HTTP://127.0.0.1:7545` for the RCP SERVER, `7545` for the PORT NUMBER and `5777` for the NETWORK ID) in the `module.exports[networks][development][host]` configuration value of the `$PATH_TO_REPO_FOLDER/SPARTA/blockchain/truffle-config.js` file (lines 68, 69, 70).

At this stage, the smart contract can be deployed onto the blockchain. To do so, open a new terminal, navigate to the `SPARTA/sh` folder, and run 
```terminal
edo@ubuntu-home:SPARTA/sh#:~$ ./deployment.sh
```
and wait for the deployment of the contract on-chain. This script will also put the correct smart contract address into the .env files inside the CC1 and CCU2.

## Set up the DMN table
To specify the decision logic, we use the DMN tables. Table 4 in the paper shows an example of DMN. The corresponding XML file of that DMN is in [XML file](https://github.com/apwbs/SPARTA/blob/main/src/dmnparser/xmls/running_example.xml). Otherwise, if you want to specify your decision logic follow the instructions below. 

### Download and launch Camunda
[Download Camunda](https://camunda.com/download/modeler/) in a directory of your choice. The downloaded file is a `.tar.gz` file (e.g., `camunda-modeler-5.44.0-linux-x64.tar.gz`). Extract the file to obtain the corresponding folder (e.g., `camunda-modeler-5.44.0-linux-x64`; we will refer to it as `$CAMUNDA_DIR`). Then open a new terminal and run the following: 
```terminal
edo@ubuntu-home:~$ cd $CAMUNDA_DIR && cd $CAMUNDA_DIR (two times is correct) 
``` 
At this stage, we can see the executable file of Camunda (e.g., `camunda-modeler`; we will refer to it as `$CAMUNDA_FILE`). Finally, we can launch Camunda:
```terminal
edo@ubuntu-home:/CAMUNDA_DIR#:~$ ./$CAMUNDA_FILE
```
A new Camunda instance should be running now. 

### Create the DMN table
Select `DMN diagram` under Camunda 8 in the window. You should see a page simlar to this:
![alt text](images/Camunda-homepage.png "Title")

At this point, click on the blu square inside the rectangular. Fill-in the table with the decision logic. If you want to specify FEEL formulas, to perform aggregations, use `context` as the `Type` of the input column (if `context` is not an option in drop-down menu, just write it with the keyboard). Note that the name you give to the DMN table, must be the same you put in the ALFA policy. See [Set up the structs](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-requests-receiver). Click `Edit DRD` to go to the previous page. To see the corresponding XML file, click `XML` at the bottom-left of the camunda window (notice the red circle around it to make it visible). Copy-paste the XML and click again the same `XML` button in the bottom left to go back. Create a file and save it with the `.xml` extension inside the [`src/dmnparser/xmls`](https://github.com/apwbs/SPARTA/tree/main/src/dmnparser/xmls) folder. For example, the XML file that corresponds to the DMN table of the paper is saved as `running_example.xml`.


### Transform the DMN table into executable Go code (executed inside the CCU)
To transform the just aforementioned XML file corresponding to a DMN table into Go code which will be executed inside the CCU, move inside the sh folder and then run:

```terminal
edo@SPARTA:/sh#:~$ ./dmn_parser.sh --xml ../src/dmnparser/xmls/running_example.xml
```

The flag `--xml` allows you to specify the XML file input you want to transform into Go code. You will see an output like:
```terminal
Generated function written to ../../decisionfunctions/PatientPrioritizationWithAggr.go
Generated/updated DecisionRegistry at ../../decisionfunctions/registry.go
```
This means that the corresponding Go code is in [`PatientPrioritizationWithAggr.go`](https://github.com/apwbs/SPARTA/blob/main/src/decisionfunctions/PatientPrioritizationWithAggr.go). Then, the [`registry.go`](https://github.com/apwbs/SPARTA/blob/main/src/decisionfunctions/registry.go) script is automatically generated and updated as you create Go code from XML. It is used to allow the code invoke the desired function when asked by the Decider. In this way, everything is automated and you do not need any further action. 

## Set up the structs
The structs are the data structures the CCU needs to know to handle the data. We assume that the input data is in the format of a JSON file. Considering the running example of the paper and Table 1, you can find a JSON example of a Patient in [patient.json](https://github.com/apwbs/SPARTA/blob/main/src/inputfiles/patient.json). To generate the corresponding Go struct to be used inside the CCU to handle each Patient, do the following:

```terminal
edo@SPARTA:/sh#:~$ ./structgen.sh --struct_name Patient --input_file ../src/inputfiles/patient.json --decision_inputs ../src/dmnparser/xmls/running_example.xml
```

Here, `--struct_name` allows you to decide the name of the data structure, `--input_file` corresponds to the input JSON file representing a Patient, and `--decision_inputs ` is the `.xml` file of the corresponding DMN table. The latter needs to matched the input columns of the DMN table with the fields of the JSON file.

You will se the resulting Patient structure inside [structs.go](https://github.com/apwbs/SPARTA/blob/main/src/utils/structures/structs.go). As you can notice, also a `Light` version of the same structure is generated. This lighter version is composed by the fields that are necessary for the decision. In this example, `patient.json` has a lot more fields than the necessary ones for making the decision (the columns of the DMN table). To save memory space, as repored in the evaluation phase of the paper, we automatically generate a lighter version of the structure to store only the fields necessary for the decision.

## Generate and store on-chain the IPNS Keys
To genearte the IPNS Keys run:

```terminal
edo@SPARTA:/sh#:~$ ./ipns_key_gen.sh --key_name Patient
```

With `--key_name` you specify the name of the IPNS Key. In this example, we used the same name of the Structure for easy of use. You will notice that a second IPNS Key with `Light` is automatically created. Both keys are stored in the .env files of the CCUs.

To store on-chain these IPNS Keys, run:
```terminal
edo@SPARTA:/sh#:~$ ./ipns_key_chain.sh
```

This script automatically looks for all the IPNS Keys inside the .env file of the invoked CCU and stores them on-chain.

## Set up the requests receiver
The last thing to instantiate is the script that receives the client's requests. An example is the DeSObj you can find in the Listing 4 of the paper. That Listing 4 shows the corresponding decision function invoked by the user. As specified in the step above, the name of the policy must be the same of the DMN table. For example, the DMN in the step before is named `PatientPrioritizationWithAggr`, so the name in the ALFA policy is policy `PatientPrioritizationWithAggr{ [...] }`. 

To generate the DeSObj from the ALFA file, run the following:
```terminal
edo@SPARTA:/sh#:~$ ./desobj_builder.sh --policy ../src/alfaparser/policy.alfa
```

This script automatically updates the `teeserver_receiver.go` script adding the functions to handle, and generates the `desobj.go` script that actually implements the functions inside the ALFA script.



## All set!
Congratulations! You have just finished setting up the preliminary operations. Feel free to take a well-deserved moment of pride! Then, read next: [Run SPARTA locally](https://github.com/apwbs/SPARTA/wiki/Run-SPARTA-locally).

