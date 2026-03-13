- [Set up the Certification Authority](#set-up-the-certification-authority)
- [Generate public and private keys for users](#generate-public-and-private-keys-for-users)
- [Generate certificates for users by the CA](#generate-users-certificates)
- [Prepare CCU](#prepare-ccu)
- [Seed exchange phase](#seed-exchange)
- [Client compile](#client-compile)
- [Client sending documents](#client-data-sending)
- [Client asks for decision](#client-decision-support)

## Set up the Certification Authority
The first thing to do is to instantiate the Certification Authority (CA) since it is responsible for generating all users' certificates. To be considered instantiated, the CA must have a private and public Elliptic Curve Digital Signature Algorithm (ECDSA) key pair. To do so, move to the sh folder with:
```terminal
edo@tee-terminal:~/SPARTA/sh$ cd sh
```
and run 
```terminal
edo@tee-terminal:~/SPARTA/sh$ sh start_ca.sh
```
In this way, the private and public key of the CA will be generated in `src/certauth/privkey` and `src/certauth/pubkey`, respectively. The CA uses its private key to sign the users' certificates, while its public key will be used to check certificates validity by the other users. 


















## Generate public and private keys for users
This key pair is an ECDSA key pair too and it is used to sign and verify signatures. In this example, the users will be the Client, the CC1 and the CC2. Starting from the client, run the following to generate public and private ECDSA keys.
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./gen_user_keys.sh --pub src/client/pubkey/publicKey.pem --priv src/client/privkey/privateKey.pem
```
Then, run these commands for the CC1 and CC2, respectively.
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./gen_user_keys.sh --pub src/teeserver/pubkey/publicKey.pem --priv src/teeserver/privkey/privateKey.pem
```
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./gen_user_keys.sh --pub src/tee/pubkey/publicKey.pem --priv src/tee/privkey/privateKey.pem
```
With `--pub` and `--priv` you specify the location for the public and private keys, respectively.




























## Generate certificates for users by the CA
The CA generates X.509 certificates for the users (client, CC1 and CC2). Such certificates are necessary to certify users' attributes and  ECDSA public key. An example is Listing 1 of the paper [A TEE-based Approach for Security and Privacy in Decision Support
](https://arxiv.org/abs/2509.02413) that represents the certificate for the Central Medical Hub. To generete these certificates run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./gen_user_certificates.sh --pub src/client/pubkey/publicKey.pem --attributes IdentificationNumber="IT-001-2000",Role="MedicalHub",Country="Italy",IDCheck=True
```
Then, run these commands for the CC1 and CC2, respectively.
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./gen_user_certificates.sh --pub src/teeserver/pubkey/publicKey.pem --attributes certified=CCU1
```
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./gen_user_certificates.sh --pub src/tee/pubkey/publicKey.pem --attributes certified=CCU2
```
With `--pub` you pass the ECDSA public key of that user generated in [Generate public and private keys for users](https://github.com/apwbs/SPARTA/wiki/Run-SPARTA-locally#generate-public-and-private-keys-for-users). With `--attributes` you specify the attributes for that particular user. For the Decider, we specify the same attributes of Listing 1 of the paper. Change the attributes accordingly to your scenario.






























## Seed exchange
Before running the CCUs, they need to be compiled and signed. After that, they are ready to exchange the necessary seed. Finally, they are ready to listen to requests from the clients. 

### Prepare CCU phase
As mentioned above, we have two CCUs in this example, so open two different terminals (e.g., `edo@tee-terminal1:~/SPARTA/sh$` for CCU1 and `edo@tee-terminal2:~/SPARTA/sh$` for CCU2).

In such terminals run, respectively:
```terminal
edo@tee-terminal1:~/SPARTA/sh$ ./prepare_ccu.sh --ccu ccu1
```
and
```terminal
edo@tee-terminal2:~/SPARTA/sh$ ./prepare_ccu.sh --ccu ccu2
```



### Seed exchange between CCUs
The seed exchange phase is very important since it allows all the involved CCUs to share the same seed that will be used as a base for all the cryptographic keys generation. This is important since in this way the CCUs will generate the keys deterministically, so the CCUs will be interscambiable. To perform the key exchanges as explain in the paper, you must select which CCU generates the seed and sends it to the ohter. Here we assume that CCU1 generates the sends and sends it to CCU2.

```terminal
edo@tee-terminal1:~/SPARTA/sh$ ./exchange_seed.sh --ccu ccu1 --sender_role ccu1
```
and
```terminal
edo@tee-terminal2:~/SPARTA/sh$ ./exchange_seed.sh --ccu ccu2 --sender_role ccu1
```

If you prefer that CCU2 generates and send the seed, run:
```terminal
edo@tee-terminal1:~/SPARTA/sh$ ./exchange_seed.sh --ccu ccu1 --sender_role ccu2
```
and
```terminal
edo@tee-terminal2:~/SPARTA/sh$ ./exchange_seed.sh --ccu ccu2 --sender_role ccu2
```





































## Client sending documents
In this phase, the client sends the documents to the CCUs, so they can encrypt and store on IPFS. In the Decision phase, the CCUs retrieve the data from IPFS, decrypt it and use it to make decisions.

### Client compile
Before making requests to the two CCUs, compile the Client. To do so, open a new terminal, move to the sh folder and run:

```terminal
edo@tee-terminal:~/SPARTA/sh$ ./compile_client.sh
```

**NOTE**: If you closed Ganache, you also need to restart it and keep the Ganache console and its GUI open. Within a default terminal, navigate to the Ganache folder and run
```terminal
edo@ubuntu-home:/GANACHE_DIR#:~$ ./$GANACHE_FILE
```
where `$GANACHE_FILE` is the AppImage file you [installed](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-smart-contract) and open the [previously created workspace](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache).

**NOTE**: You need IPFS up and running. So, open a new terminal and run:
```terminal
edo@tee-terminal:~/SPARTA$ ipfs daemon
```

**NOTE**: You need the Reuqest Manager up and running. So, move to the sh folder and run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./run_queue.sh
```

### Client sends data
To send data to the CCU, run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./write_data.sh --function WritePatientData --input_file ../inputfiles/patient.json --ipnsKey Patient
```
With `--function` you specify which function of the DeSObj you want to execute [Set up the DeSObj](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-desobj), with `--input_file` you specify the input JSON file, and with `--ipnsKey` you specify the IPNS key to use as described in [Generate IPNS Keys](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#generate-ipns-keys). 












## Client asks for decision
To ask for a decision to the CCU, run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./decision_suppport.sh --function PatientPrioritizationRE --ipnsKey Patient
```

With `--function` you specify which function of the DeSObj you want to execute [Set up the DeSObj](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-desobj) and with `--ipnsKey` you specify the IPNS key to use as described in [Generate IPNS Keys](https://github.com/apwbs/SPARTA/wiki/Requirements,-installation-and-preliminary-operations#generate-ipns-keys).  


That’s it. Have fun!