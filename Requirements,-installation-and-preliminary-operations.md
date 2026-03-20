- [Download the SPARTA GitHub Repository](#download-the-sparta-github-repository)
- [Set up the DMN table](#set-up-the-dmn-table)
- [Transform the DMN table into executable Go code (executed inside the CCUs)](#transform-the-dmn-table-into-executable-go-code-executed-inside-the-ccus)
- [Set up the structs](#set-up-the-structs)
- [Generate IPNS Keys](#generate-ipns-keys)
- [Set up the smart contract](#set-up-the-smart-contract)
- [Store the IPNS Keys on-chain](#store-the-ipns-keys-on-chain)
- [Set up the requests receiver](#set-up-the-requests-receiver)

All the following steps have been tested with a machine equipped with a Linux (Ubuntu) operating system distribution. As a Trusted Execution Environment we resort to an [Intel SGX](https://sgx101.gitbook.io/sgx101/), encoded in Go through the [EGo framework](https://docs.edgeless.systems/ego). If you use another OS and face some issues, please do not hesitate to contact [edoardo.marangone@uniroma1.it](mailto:edoardo.marangone@uniroma1.it) for help. 








## Download the SPARTA GitHub Repository
Clone this repo on your computer with 
```terminal
edo@ubuntu-home:~$ git clone https://github.com/apwbs/SPARTA.git
```
In our case, we connect to the TEE with SSH. Then, we move to `SPARTA/sh` folder inside the TEE as from now on that is the environment from which we operate:
```terminal
edo@tee-terminal:~$ cd SPARTA/sh
```
At the end we find ourself in this directory ready to start:
```terminal
edo@tee-terminal:~/SPARTA/sh$
```

**NOTE**: For this Wiki, we assume to have two TEEs to work with. In the contest of the paper, we call them ***Confidential Computing Units (CCUs)***, more in detail CCU1 and CCU2. More information can be found in the paper [A TEE-based Approach for Security and Privacy in Decision Support](https://arxiv.org/abs/2509.02413). So, we  assume to have two open terminals: terminal `edo@tee-terminal1:~/SPARTA/sh$` for CCU1, and terminal `edo@tee-terminal2:~/SPARTA/sh$` for CCU2.



















## Set up the DMN table
To specify the decision logic, we use the Decision Model and Notation (DMN) tables. Table 4 in the paper shows the DMN of the running example. The corresponding XML file of that DMN can be found in [XML file](https://github.com/apwbs/SPARTA/blob/main/src/dmnparser/xmls/running_example.xml). Otherwise, if you want to specify your decision logic and obtain the corresponding XML to use in this Wiki, follow the instructions below. 

### Download and launch Camunda
[Download Camunda](https://camunda.com/download/modeler/) in a directory of your choice in a `normal terminal` (not inside the TEE, e.g., `edo@ubuntu-home:~$`). The downloaded file has extention `.tar.gz` (e.g., `camunda-modeler-5.44.0-linux-x64.tar.gz`). Extract the file to obtain the corresponding folder (e.g., `camunda-modeler-5.44.0-linux-x64`; we will refer to it as `$CAMUNDA_DIR`). Then open a new normal terminal and run the following:
```terminal
edo@ubuntu-home:~$ cd $CAMUNDA_DIR && cd $CAMUNDA_DIR (two times is correct) 
``` 
At this stage, we can see the executable file of Camunda (e.g., `camunda-modeler`; we will refer to it as `$CAMUNDA_FILE`). Finally, we can launch Camunda:
```terminal
edo@ubuntu-home:~/CAMUNDA_DIR$ ./$CAMUNDA_FILE
```
A new Camunda instance should be running now. 

### Create the DMN table
Select `DMN diagram` under Camunda 8 in the window. Then, you should see a page similar to this:
![alt text](images/Camunda-homepage2.png "Title")

At this point, click on the blu square inside the blu rectangular (denoted with a blu 1). Then, you should see a page similar to this:
![alt text](images/DMN-table.png "Title")

Fill-in the table with the decision logic. The final outcome should be similar to Table 4 of the paper. If you want to specify your own FEEL formulas to perform aggregations, use `context` as the `Type` of the input column. The type of the table can be modified when clicking on the green rectangular in the picture (denoted with a green 2). If `context` is not an option in drop-down menu you see when clicking on the green rectangular, just write it with the keyboard. 

**NOTE**: The name you give to the DMN table (violet rectangular with a violet number 3), must be the same you put in the ALFA policy. See [Set up the requests receiver](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-requests-receiver). 

Click `Edit DRD` to go to the previous page. To see the corresponding `XML` file, click `XML` at the bottom-left of the camunda window (notice the red rectangular around it with a red 4 to make it visible). Copy-paste the `XML` code and click again the same `XML` button in the bottom left to go back. Create a file and save it with the `.xml` extension inside the [`src/dmnparser/xmls`](https://github.com/apwbs/SPARTA/tree/main/src/dmnparser/xmls) folder. For example, the `XML` file that corresponds to the DMN table of the paper is saved as `running_example.xml` in that folder.



























## Transform the DMN table into executable Go code (executed inside the CCUs)
The DMN table of the step above specify the decision logic to follow to make decisions. These decisions are made by the CCUs. To allow the CCU to do so, it must run Go code inside it. So, we need to transform the `XML` file of the DMN table into Go code. To transform the just created `XML` file corresponding to a DMN table into Go code which will be executed inside the CCU, move inside the sh folder and then run:

```terminal
edo@tee-terminal:~/SPARTA/sh$ ./dmn_parser.sh --xml ../src/dmnparser/xmls/running_example.xml
```

The flag `--xml` allows you to specify the `XML` input file to transform into Go code. You will see an output like:
```terminal
Generated function written to ../../decisionfunctions/PatientPrioritizationWithAggr.go
Generated/updated DecisionRegistry at ../../decisionfunctions/registry.go
```
This means that the corresponding Go code is in [`PatientPrioritizationWithAggr.go`](https://github.com/apwbs/SPARTA/blob/main/src/decisionfunctions/PatientPrioritizationWithAggr.go). The [`registry.go`](https://github.com/apwbs/SPARTA/blob/main/src/decisionfunctions/registry.go) script is automatically generated and updated as you create Go code from XML. It is used to allow the CCU invoke the desired function when asked by the Decider. In this way, everything is automated and you do not need any further action. 

























## Set up the structures
The `structs` are the data structures the CCU needs to know to handle the data. We assume that the input data is in the format of a JSON file. Considering the running example of the paper and Table 1, you can find a JSON example of a Patient in [patient.json](https://github.com/apwbs/SPARTA/blob/main/src/inputfiles/patient.json). To generate the corresponding Go struct to be used inside the CCU to handle each Patient, do the following:

```terminal
edo@tee-terminal:~/SPARTA/sh$ ./structgen.sh --struct_name Patient --input_file ../src/inputfiles/patient.json --decision_inputs ../src/dmnparser/xmls/running_example.xml
```

Here, `--struct_name` allows you to decide the name of the data structure, `--input_file` corresponds to the input JSON file representing a Patient, and `--decision_inputs ` is the `.xml` file of the corresponding DMN table. The latter needs to matched the input columns of the DMN table with the fields of the JSON file.

You will se the resulting Patient structure inside [structs.go](https://github.com/apwbs/SPARTA/blob/main/src/utils/structures/structs.go). As you can notice, also a `Light` version of the same structure is generated. This lighter version is composed by the fields that are necessary for the decision. In this example, `patient.json` has a lot more fields than the necessary ones for making the decision (the columns of the DMN table). To save memory space, as repored in the evaluation phase of the paper, we automatically generate also a lighter version of the structure to store only the fields necessary for the decision.
























## Generate IPNS Keys
InterPlanetary File System (IPFS) is a distributed system designed for file storage and access. When a file is uploaded to IPFS, it generates a content-addressed resource locator based on its hash (e.g., `QmbPg[...]shTg9`). IPFS supports mutable pointers that allow content updates without changing the shared reference. Specifically, InterPlanetary Name System (IPNS) enables the creation of mutable pointers,
known as IPNS names (or keys). An example is: `PatientsWAggrKey:QmbPg[...]shTg9`. These keys point to the content-addressed locators, and can be updated with newer locators while retaining the verifiability of content addressing.

[Download IPFS](https://ipfs.tech/). It contains [IPNS](https://docs.ipfs.tech/concepts/ipns/). To install IPFS, [install IPFS](https://docs.ipfs.eth.link/install/command-line/#linux) follow the instructions. 

To genearte the IPNS Keys run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./ipns_key_gen.sh --key_name Patient
```

With `--key_name` you specify the name of the IPNS Key. In this example, we used the same name of the Structure for ease of use. You will notice that a second IPNS Key with `Light` is automatically created. Both keys are stored in the `.env` files of the CCUs since the CCUs are responsible to store on-chain these keys [see next step](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-smart-contract).































## Set up the smart contract
In this step, we download Ganache to simulate a blockchain, we deploy the necessary smart contract and then store on-chain the IPNS keys generated in the previous step - see [Generate IPNS Keys](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#generate-ipns-keys).



### Download and launch Ganache
[Download Ganache](https://archive.trufflesuite.com/ganache/) in a directory of your choice in a `normal terminal` (from now on, `$GANACHE_DIR`). The downloaded file is an app-image executable (e.g., `ganache-2.7.1-linux-x86_64.AppImage`; we will refer to it as `$GANACHE_FILE`). Open a new terminal and run the following: 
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



### Set the environment
After deploying the contract, move to the `SPARTA/src` folder of the two CCUs, namely `teeserver` for CC1 and `tee` for CCU2, and open the `.env` file with a text editor. 
Below, you can find a default example of which entries the file must contain with regards to the running example of the paper:
```python
# Path to the public key of the Certification Authority
CA_CERT_PATH="<path_to_ca_public_key>"

# Blockchain environment
CONTRACT_ADDRESS_SPARTA="<smart_contract_address>"
ETHEREUM_NODE_URL="<http_blockchain_url>"
CCU_BLOCKCHAIN_ADDRESS="<address>"
CCU_BLOCKCHAIN_PRIVATE_KEY="<key>"

# IPNS Keys
# The IPNS Keys generated in the `Generate IPNS Keys` step will be displayed here. We put some examples for clarity.
IPNS_KEY_PATIENT="<ipns_key>"
IPNS_KEY_PATIENT_LIGHT="ipns_key"

IPNS_KEY_CARRIER="<ipns_key>"
IPNS_KEY_CARRIER_LIGHT="<ipns_key>"

IPNS_KEY_VACCINATIONCENTER="<ipns_key>"
IPNS_KEY_VACCINATIONCENTER_LIGHT="<ipns_key>"
```

**NOTE**: The private keys are _not_ supposed to be stored in a file in-clear in production environments. We do so in this demo for the sake of simplicity.

The file should appear as follows
```python
# Path to the public key of the Certification Authority
CA_CERT_PATH="../certauth/pubkey/ca_cert.pem"

# Blockchain environment
CONTRACT_ADDRESS_SPARTA="0xB0F2E5c0E6ca8Ebfea09485396191EBdDdebc8Fd"
ETHEREUM_NODE_URL="HTTP://127.0.0.1:7545"
CCU_BLOCKCHAIN_ADDRESS="0x4F2d283adCC843F3617ca96E2AE91f540840DFaE"
CCU_BLOCKCHAIN_PRIVATE_KEY="0x59d9d9cea7961ed06862815be296328a93dcf22cc832ad0b2fadd515a8d34bc0"

# IPNS Keys
IPNS_KEY_PATIENT="k51qzi5uqu5dhlky58m52l649552wm6zh3wtxxxtsjj0g6pnz5ioownznmi8j9"
IPNS_KEY_PATIENT_LIGHT="k51qzi5uqu5dhv4cblr6kcp2zfbm68jdjvlbor0fgxx3ifega26gnhlm189fpb"

IPNS_KEY_CARRIER="k51qzi5uqu5dgm131h44l15ryfsutrnfnf9njisebz1vxjszs56lq6lgq5ib5d"
IPNS_KEY_CARRIER_LIGHT="k51qzi5uqu5djds2w5q3eyqorhlax8dwbmkie9p1bxoffpcvr5samawccmi8u7"

IPNS_KEY_VACCINATIONCENTER="k51qzi5uqu5djmpzv2pw4j3psl7b7n3br5qayuoeyci8g7qm33h55pwwk18tjy"
IPNS_KEY_VACCINATIONCENTER_LIGHT="k51qzi5uqu5dmael7ht4mi0znho2uob9hnnny3k0425iqvnrdlxoyu4crbgj6e"
```
These pre-built addresses and private keys are from the accounts generated within the Ganache workspace from the Mnemonic of the [simplified start-up](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache).

If you choose the [simplified start-up](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache), it should already be ready to run with the right accounts from Ganache. The only difference should be the value of the parameter "CONTRACT_ADDRESS_SPARTA". 

On the other hand, if you choose the [standard start-up](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache), you need to modify the file and provide for each role a configuration address/key pair from Ganache. In Ganache, the addresses are in clear and the associated private keys can be found by clicking on the key icons to the right. This procedure may require a few copy-paste rounds. Please make sure to put the right values in the right spots!

At this stage, the smart contract can be deployed onto the blockchain. To do so, open a new `normal terminal`, navigate to the `SPARTA/sh` folder, and run 
```terminal
edo@ubuntu-home:~/SPARTA/sh$ ./deployment.sh
```
and wait for the deployment of the contract on-chain. This script will also put the correct smart contract address into the `.env` files inside the CC1 and CCU2.








































## Store the IPNS Keys on-chain
To store on-chain the IPNS keys generated in [Generate IPNS Keys
](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#generate-ipns-keys), run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./ipns_key_chain.sh --ccu $CCU#
```
Where `$CCU#` corresponds to the CCU you want to use to fire the transactions. In this case, you can use `CCU1` or `CCU2`.
This script automatically looks for all the IPNS Keys inside the `.env` file of the invoked CCU and stores them on-chain.














































## Set up the DeSObj
The last thing to instantiate is the script that receives the client's requests, namely the Decision Support Object (DeSObj). A part of the script is the DeSObj you can find in the Listing 4 of the paper. It shows the corresponding decision function invoked by the user. The complete DeSObj can be found at [DeSObj for CC1](https://github.com/apwbs/SPARTA/blob/main/src/teeserver/receiver/desobj.go) and [DeSObj for CC2](https://github.com/apwbs/SPARTA/blob/main/src/tee/receiver/desobj.go). As specified in the **NOTE** in [Set up the DMN table](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-dmn-table), the name of the policy must be the same of the DMN table. 

For example, the following picture shows the DMN table of the paper (Table 4).
![alt text](images/DMN-table-paper.png "Title")
And you can see the name of the table: `PatientPrioritizationWithAggr`.

The following is part of the [ALFA policy script](https://github.com/apwbs/SPARTA/blob/main/src/alfaparser/policy.alfa) that specifies this decision to be made inside the CCUs. 
![alt text](images/alfa_policy1.png "Title")

The name of the policy is `PatientPrioritizationWithAggr` matching the one of the table.

To generate the DeSObj from the ALFA file, run the following:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./desobj_builder.sh --alfa_script ../src/alfaparser/policy.alfa
```

With `--alfa_script` you can specify the input ALFA file you want to process. This script automatically updates the `teeserver_receiver.go` script adding the functions to handle, and generates the `desobj.go` script that actually implements the functions inside the ALFA script. The `desobj.go` script corresponds to [DeSObj for CC1](https://github.com/apwbs/SPARTA/blob/main/src/teeserver/receiver/desobj.go) and [DeSObj for CC2](https://github.com/apwbs/SPARTA/blob/main/src/tee/receiver/desobj.go). 








## All set!
Congratulations! You have just finished setting up the preliminary operations. Feel free to take a well-deserved moment of pride! Then, read next: [Run SPARTA locally](https://github.com/apwbs/SPARTA/wiki/Run-SPARTA-locally).