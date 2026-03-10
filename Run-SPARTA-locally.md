- [Set the environment](#set-the-environment)
- [Initialize the SPARTA application](#initialize-the-sparta-application)
- [Document ciphering](#document-ciphering)
- [Access to data](#access-to-data)

## Set the environment
After deploying the contract, move to the `SPARTA/src` folder and open the .env file with a text editor as follows
```terminal
edo@SPARTA:src/teeserver#:~$ nano .env
```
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
# The IPNS Keys generated will be displayed here. We put here some examples.
IPNS_KEY_PATIENT="<ipns_key>"
IPNS_KEY_PATIENT_LIGHT="ipns_key"

IPNS_KEY_CARRIER="<ipns_key>"
IPNS_KEY_CARRIER_LIGHT="<ipns_key>"

IPNS_KEY_VACCINATIONCENTER="<ipns_key>"
IPNS_KEY_VACCINATIONCENTER_LIGHT="<ipns_key>"
```
Here we have the association between private keys and addresses to the core components of MARTSIA and its actors (please find more information about their functionalities on the [MARTSIA conference paper](https://arxiv.org/abs/2303.17977) and on the [MARTSIA extended paper](https://arxiv.org/abs/2308.03791)).

The constants associated with the actors are all in the form `<ACTOR>_ADDRESS` and `<ACTOR>_PRIVATEKEY`.

**Notice** that the private keys are _not_ supposed to be stored in a file in-clear in production environments. We do so in this demo for the sake of simplicity.

By default, the file should appear as follows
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
These pre-built addresses and private keys are from the accounts generated within the Ganache workspace from the Mnemonic of the [simplified start-up](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache).

If you choose the [simplified start-up](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache), it should already be ready to run with the right accounts from Ganache. The only difference should be the value of the parameter "CONTRACT_ADDRESS_MARTSIA". 

On the other hand, if you choose the [standard start-up](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache), you need to modify the file and provide for each role a configuration address/key pair from Ganache. In Ganache, the addresses are in clear and the associated private keys can be found by clicking on the key icons to the right. This procedure may require a few copy-paste rounds. Please make sure to put the right values in the right spots!

Here, if you want, you can customize the system, for example change the number of Authorities or the actors.

If you chose another "Common Name" during the [generation of the SSL Certificates for the server](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#generate-the-ssl-certificates), you need to change the value of the "SERVER_SNI_HOSTNAME" parameter.

To conclude, move to the `MARTSIA-Demo/sh_files` within your container and run
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh db_and_IPFS.sh
``` 
In this manner, we create the auxiliary relational tables to store temporary data (yellow pages, seeds, RSA private keys, etc.) and we start IPFS.

Let this service instance run on its own.

If you ever wish to reset all the auxiliary relational tables to start from scratch you can run the following command
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh reset_db.sh
```

## Set up the Certification Authority

The first thing to do is to instantiate the Certification Authority (CA) since it is responsible for generating all users' certificates. To do so, move to the sh folder with:
```terminal
edo@SPARTA: cd sh
```
and run 
```terminal
edo@SPARTA: sh start_ca.sh
```
In this way, the private and public key of the CA will be generated in `src/certauth/privkey` and `src/certauth/pubkey`, respectively. The CA uses its private key to sign the users' certificates, while its public key will be used to check certificates validity by the other users. 

## Generate public and private keys for users
This key pair is a ECDSA key pair used to sign and verify signatures. In this example, the users will be the Client, the CC1 and the CC2. Starting from the client, run the following the generate public and private keys.
```terminal
edo@SPARTA: ./gen_user_keys.sh --pub src/client/pubkey/publicKey.pem --priv src/client/privkey/privateKey.pem
```
Then, run these commands for the CC1 and CC2, respectively.
```terminal
edo@SPARTA: ./gen_user_keys.sh --pub src/teeserver/pubkey/publicKey.pem --priv src/teeserver/privkey/privateKey.pem
```
```terminal
edo@SPARTA: ./gen_user_keys.sh --pub src/tee/pubkey/publicKey.pem --priv src/tee/privkey/privateKey.pem
```

## Generate certificates for users by the CA
To generate the certificates for the users (client, CC1 and CC2) with the desired attributes. Change the attributes accordingly to your scenario. An example of such certificate is the listing 1 in the paper. It represents the certificate for the client, and the same attributes are used here. 
```terminal
edo@SPARTA: ./gen_user_certificates.sh --pub src/client/pubkey/publicKey.pem --attributes IdentificationNumber="IT-001-2000",Role="MedicalHub",Country="Italy",IDCheck=True
```
Then, run these commands for the CC1 and CC2, respectively.
```terminal
edo@SPARTA: ./gen_user_certificates.sh --pub src/teeserver/pubkey/publicKey.pem --attributes certified=CCU1
```
```terminal
edo@SPARTA: ./gen_user_certificates.sh --pub src/tee/pubkey/publicKey.pem --attributes certified=CCU2
```

## Initialize the MARTSIA-Demo application

Every time you wish to play with MARTSIA, a terminal with the container instance up and running is necessary.
If you do not have any opened container, neither IPFS, execute this command and **perform the actions above**:
```terminal
edo@ubuntu-home:~$ docker start martsia_ethereum_container && docker attach martsia_ethereum_container
```
If you encounter a permission error, re-run
```terminal
edo@ubuntu-home:~$ sudo chmod 666 /var/run/docker.sock
```
or create a Docker group to solve the problem once and for all following [this Docker documentation](https://docs.docker.com/engine/install/linux-postinstall/).

**NOTE**: If you closed Ganache, you also need to restart it and keep the Ganache console and its GUI open. Within a default terminal, navigate to the Ganache folder and run
```terminal
edo@ubuntu-home:~$ ./$GANACHE_FILE
```
where `$GANACHE_FILE` is the AppImage file you [installed](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-smart-contract) and open the [previously created workspace](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache).

Then, run a new Docker instance with
```terminal
edo@ubuntu-home:~$ docker exec -it martsia_ethereum_container bash
```

You can find the following set of default roles in `MARTSIA-Demo/json_files/roles.json`:
```json
{
    "MANUFACTURER": "MANUFACTURER@AUTH1",
    "INTERNATIONAL_SUPPLIER": ["INTERNATIONAL@AUTH2", "SUPPLIER@AUTH3", "SUPPLIER@AUTH4"],
    "NATIONAL_CUSTOMS": ["CUSTOMS@AUTH1", "CUSTOMS@AUTH4"],
    "INTERNATIONAL_CUSTOMS": ["CUSTOMS@AUTH1", "INTERNATIONAL@AUTH2"],
    "INTERNATIONAL_CARRIER": ["INTERNATIONAL@AUTH3", "CARRIER@AUTH2"]
}
```
If you defined in the `.env` file different actors or you want to change these attributes, feel free to edit this file.

To initialize MARTSIA using a custom metadata file (say, `$CUSTOM_FILE`), within the Docker container, run the following command from the `MARTSIA-Demo/sh_files` folder

```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh certifications.sh --input $CUSTOM_FILE
```

For example, we initialize MARTSIA using the `roles.json` file in the `MARTSIA-Demo/json_files` folder

```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh certifications.sh --input ../json_files/roles.json
```

This command stores on chain the necessary metadata about all the Readers, including their attributes and blockchain addresses.

The registration of the actors’ metadata triggers the start of a new process instance. You should read among the output lines something like the following
```
process instance id: 14925635490112570688
```
The process instance identifier will be automatically added to the `MARTSIA-Demo/src/.env` file.

## Initializing Authorities

### Method 1: Multiple Consoles

To initialize the Authorities, move to `MARTSIA-Demo/sh_files` from a regular console (not inside the container) and execute the following command:

```terminal
edo@ubuntu-home/MARTSIA-Demo/sh_files:~$ bash authorities.sh
```

This script will start "n" consoles, depending on how many Authorities there are. At the end of this operation, all the Authorities will be initialized and ready to answer requests for partial decryption keys from the actors.

You should see the Authority servers up and running, listening for partial decryption key requests like this (the IP could be different):

```
[STARTING] server is starting...
[LISTENING] Server is listening on 192.168.1.21
```
You should leave the consoles in IDLE.


### Method 2: Single Console

Alternatively, you can start all Authorities within a single console:

1. Open a new Docker instance:
   ```terminal
   edo@ubuntu-home:~$ docker exec -it martsia_ethereum_container bash
   ```
2. Change directory:
   ```terminal
   edo@docker-container:#:~$ cd /MARTSIA-Demo/sh_files
   ```
3. Run the alternative script:
   ```terminal
   edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh authorities_Single_Console.sh
   ```

This method keeps all Authority processes within a single console instead of opening multiple terminal instances. Also in this case, you should leave the console in IDLE.

## Document ciphering
The text documents or binary files to be encrypted must be saved into a folder (from now on, `$PATH_TO_INPUTFILES_FOLDER`). In this example, we use the `MARTSIA-Demo/input_files` folder, where four example items are preloaded (`export_document_slice1.pdf`, `export_document_slice2.pdf`, `export_document_slice3.pdf` and `export_document_slice4.pdf`).

A set of default policies to access the items is saved in the `MARTSIA-Demo/json_files/policies.json` file:
```json
{
    "export_document_slice1.pdf": "(CUSTOMS@AUTH1 or ((SUPPLIER@AUTH3 and INTERNATIONAL@AUTH2) or MANUFACTURER@AUTH1 or (CARRIER@AUTH2 and INTERNATIONAL@AUTH3)))",
    "export_document_slice2.pdf": "(CUSTOMS@AUTH1 or (SUPPLIER@AUTH4 and INTERNATIONAL@AUTH2))",
    "export_document_slice3.pdf": "((SUPPLIER@2+ and INTERNATIONAL@AUTH2) or MANUFACTURER@AUTH1)",
    "export_document_slice4.pdf": "(CUSTOMS@AUTH1 or ((SUPPLIER@AUTH3 and INTERNATIONAL@AUTH2) or MANUFACTURER@AUTH1))"
}

```
You can write your own policies, but they must be in a `.json` format, structured like the lines above (one policy per filename, which we assume to be unique). More details about the syntax can be found in [this paper](https://arxiv.org/abs/2303.17977). We shall refer to the policy file as `$POLICIES_FILE`.


To retrieve the necessary public parameters for the encryption phase and to encrypt the files, run the following command from a Docker instance within `MARTSIA-Demo/sh_files`
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh cipher.sh --sender_name $SENDER_NAME --input $PATH_TO_INPUTFILES_FOLDER --policies $POLICIES_FILE
``` 
For example, we make the "INTERNATIONAL_SUPPLIER" actor request the encryption of all files in `../input_files/` with the `../json_files/policies.json` policies with the following command 
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh cipher.sh --sender_name INTERNATIONAL_SUPPLIER --input ../input_files/ --policies ../json_files/policies.json
```
In the terminal where the "INTERNATIONAL_SUPPLIER" is running you can see the id's associated to every file (in the MARTSIA context, _slices_), along with the message id, the IPFS hash and the transaction hash. For example:
```
slice id export_document_slice1.pdf: 10965784126362483592
slice id export_document_slice2.pdf: 11205656448068653371
slice id export_document_slice3.pdf: 15419486383036832529
slice id export_document_slice4.pdf: 14387292692100591537
message id: 10136057625040568760
ipfs hash: QmTZGG1upERrfc2zFENB3LsSmnmjx9vTFehGFwNU3z5BEp
tx_hash: 0x835e3b46d75ea6cebb695d01a308837691a4dbf01cef922bae8e62aad25d94d9
```
If you wish, you can keep somewhere the message ID (henceforth, `$MESSAGE_ID`) and the slice IDs (henceforth, `$SLICE_ID)` to decipher the documents later. Alternatively, a simpler method for deciphering will be explained later.

If you want to see the encrypted document stored on IPFS, from within a terminal that has an open container, run the following command
```terminal
edo@docker-container:~$ ipfs cat $IPFS_HASH
```
Where `$IPFS_HASH` is the value ipfs hash from the last script.
For example: `ipfs cat QmTZGG1upERrfc2zFENB3LsSmnmjx9vTFehGFwNU3z5BEp`.

It is absolutely incomprehensible, isn't it?


## Access to data
This last step can be seen as two separated phases. First, the Reader asks each Authority for the portion of the final decryption key (partial decryption key) that they are responsible for generating. In the second phase, the Reader merges all the partial keys to create the final decryption key, enabling access to the documents. To simplify these steps we merged them together in a single command.

 To read the decrypted data, if needed, open a new Docker instance with 
```terminal
edo@ubuntu-home:~$ docker exec -it martsia_ethereum_container bash
```

Move to `MARTSIA-Demo/sh_files` and run
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh decipher.sh --message_id $MESSAGE_ID --slice_id $SLICE_ID --requester_name $READER_NAME --output_folder $PATH_TO_OUTPUT_FOLDER
```
`$MESSAGE_ID` is the identifier of the message and `$SLICE_ID` the item you wish to inspect. As mentioned earlier, for simplicity, in this demo, the `$MESSAGE_ID` can be specified either with the numeric identifier itself or directly as the string "last_message_id". The `$SLICE_ID` instead can be provided again as numeric identifier, as "sliceX" where X is the slice number or directly by the name of the file encrypted. `$READER_NAME` instead is the name of the Reader who is performing the action.

For example 
```terminal
edo@docker-container:/MARTSIA-Demo/sh_files#:~$ sh decipher.sh --message_id last_message_id --slice_id slice1 --requester_name MANUFACTURER --output_folder ../output_files/
```
If the policy allows it, you will see the requested item in clear in the output folder you specified. 

That’s it. Have fun!