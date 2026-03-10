- [Set up the Certification Authority](#set-up-the-certification-authority)
- [Generate public and private keys for users](#generate-public-and-private-keys-for-users)
- [Generate certificates for users by the CA](#generate-users-certificates)
- [Prepare CCU](#prepare-ccu)
- [Seed exchange phase](#seed-exchange)
- [Client compile](#client-compile)
- [Client sending documents](#client-data-sending)
- [Client asks for decision](#client-decision-support)

## Set up the Certification Authority

The first thing to do is to instantiate the Certification Authority (CA) since it is responsible for generating all users' certificates. To do so, move to the sh folder with:
```terminal
edo@tee-terminal:~/SPARTA/sh$ cd sh
```
and run 
```terminal
edo@tee-terminal:~/SPARTA/sh$ sh start_ca.sh
```
In this way, the private and public key of the CA will be generated in `src/certauth/privkey` and `src/certauth/pubkey`, respectively. The CA uses its private key to sign the users' certificates, while its public key will be used to check certificates validity by the other users. 

## Generate public and private keys for users
This key pair is a ECDSA key pair used to sign and verify signatures. In this example, the users will be the Client, the CC1 and the CC2. Starting from the client, run the following the generate public and private keys.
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

## Generate certificates for users by the CA
To generate the certificates for the users (client, CC1 and CC2) with the desired attributes. Change the attributes accordingly to your scenario. An example of such certificate is the listing 1 in the paper. It represents the certificate for the client, and the same attributes are used here. 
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

## Prepare CCU phase
As mentioned above, we have two CCUs in this example, so open two different terminals (e.g., `edo@tee-terminal1` for CCU1 and `edo@tee-terminal2` for CCU2).

In such terminals run, respectively:
```terminal
edo@tee-terminal1:~/SPARTA/sh$ ./prepare_ccu.sh --ccu ccu1
```
and
```terminal
edo@tee-terminal2:~/SPARTA/sh$ ./prepare_ccu.sh --ccu ccu2
```

## Seed exchange phase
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

## Client compile
Before making requests to the two CCUs, compile the Client. To do so, open a new terminal, move to the sh folder and run:

CGO_CFLAGS=-I/opt/ego/include CGO_LDFLAGS=-L/opt/ego/lib ego-go build client.go

## Client sending documents

**NOTE**: If you closed Ganache, you also need to restart it and keep the Ganache console and its GUI open. Within a default terminal, navigate to the Ganache folder and run
```terminal
edo@ubuntu-home:/GANACHE_DIR#:~$ ./$GANACHE_FILE
```
where `$GANACHE_FILE` is the AppImage file you [installed](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#set-up-the-smart-contract) and open the [previously created workspace](https://github.com/apwbs/MARTSIA-Demo/wiki/Requirements,-installation-and-preliminary-operations#deploy-the-smart-contract-locally-on-ganache).

**NOTE**: You need IPFS up and running. So, open a new terminal and run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ipfs daemon
```

**NOTE**: You need the Reuqest Manager up and running. So, move to the sh folder and run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./run_queue.sh
```

### Client sends data
To send data to the CCU to encrypt it, run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./write_data.sh --function WritePatientData --input_file ../inputfiles/patient.json --ipnsKey Patient
```

## Client asks for decision
To ask for a decision to the CCU, run:
```terminal
edo@tee-terminal:~/SPARTA/sh$ ./decision_suppport.sh --function PatientPrioritizationRE --ipnsKey Patient
```

That’s it. Have fun!