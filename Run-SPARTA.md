A run consists of the following three steps.

## Client sends documents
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