
# User Guide for Starting Data Transfer

We will need a file from the computer where you plan to store the data to initiate the data transfer.

## 1. From a Linux or MAC machine, in the user’s home folder:

   1.1 Send us the `id_rsa.pub` file via email (located in the `/home/user/.ssh` folder).
⚠️ **Warning** it is a hidden folder `ls -la` will reveal the folder.

   1.2 If the `.ssh` folder does not exist, run the following command:
   
  `ssh-keygen`
> [!NOTE]
> Please. Send the file attached. Copy and paste the text inside should create problems.

## 2. Preparing the Transfer

Once we receive your file, we’ll prepare the transfer on our end. You will be given access **ONLY** for your computer/user to connect to the `hilbert-cuatro.cnb.csic.es` server using `rsync` through port **2222** to your designated folder.

## 3. Python Script Delivery

We will send you a **Python** script as this **_remoteTransfer_DATE_USER_ID.py_**. 

📝 **Note**:  Normally, the script will be sent via link to avoid mail filters. 


The script contains a recursive secure rsync `rsync --progress -rlktvvv --exclude tmp -e 'ssh -p 22' cryoem@hilbert-cuatro.cnb.csic.es:.`

## 4. Executing the Script

   4.1 Provide executable permissions to the script and run it.

   `chmod +x script.py `
   `./script.py `


## 5. Troubleshooting

If an error appears or a password prompt occurs:

   ⚠️ **Warning**: Ensure you’re running the script on the same machine/user from which you sent the ID.

   ⚠️ **Warning**: Confirm that port **2222** is open at your location for `hilbert-cuatro.cnb.csic.es`. Contact your IT team if necessary.

## 6. Tips

   💡 **Tip** You can use an external HDD by plugging it into your machine and running the script.

   💡 **Tip** Reading the script, you will notice that it downloads **RAW-DATA** and the **Scipion Project** separately.

 > edit the script and add `--exclude data` if you only want to copy the Scipion Project

 > edit the script and add `--exclude project` if you only want to copy the RawData

