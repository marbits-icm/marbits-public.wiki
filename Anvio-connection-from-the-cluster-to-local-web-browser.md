This is a brief tutorial to run Anvi'o from the marbits cluster and to display it in your web browser. Made by @ramalok and @flatorre! 

Initially, we will connect to an interactive session using SLURM.

```
srun -A emm3 -c 4 --mem=20G --pty /bin/bash
``` 

Inside the session, you run the anvio process you want to display. In this case, we will run `anvi-interactive`. 

```
anvi-interactive -p merged.profiles/PROFILE.db -c contigs.db -C myMAGs -P 8787 --server-only
```

The flag `--server-only` stops anvio from trying to open a web browser connection. 
We also selected port 8787 as the port from the cluster we will be sending the information of the program.

Now we want to connect our local 8787 port to the one from the server, listening to the program.
We, therefore, create an ssh tunnel (from your local computer) that goes into the node that slurm gave you (here, node c05) and listen to that port.

```
ssh -t -t username@marbits -L 8787:localhost:8787 ssh c05 -L 8787:localhost:8787
```

Then, we open our web browser, and specify where to listen :)

```
localhost:8787 
```

Voilà!