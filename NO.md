# User Guide for Starting Data Transfer

## Download RAWDATA and ScipionProject  
*Last updated by fjchichon · 5 days ago · 1 revision*

---

## How to Download Data Using `rsync`

To initiate the data transfer, you’ll need to perform the following steps **from the computer where you plan to store the data**:

### 1. Prepare SSH Key

From a **Linux or macOS** machine:

1.1 Send us the `id_rsa.pub` file via email. It’s located in the `~/.ssh` folder.  
⚠️ *This is a hidden folder — use `ls -la` to reveal it.*

1.2 If the `.ssh` folder doesn’t exist, generate a new key pair:

bash
`ssh-keygen`


📌 Note: Please send the file as an attachment. Copy-pasting its content may cause issues.

2. Preparing the Transfer
Once we receive your key, we will enable access for your user/machine only to connect to:

Copiar
Editar
hilbert-cuatro.cnb.csic.es
You’ll use rsync through port 2222, targeting your designated folder.

3. Python Script Delivery
We’ll send you a Python script named:

Copiar
Editar
remoteTransfer_DATE_USER_ID.py
📝 Note: The script is typically sent via a download link to avoid email filtering.

It includes a command like this:

bash
Copiar
Editar
rsync --progress -rlktvvv --exclude tmp -e 'ssh -p 2222' cryoem@hilbert-cuatro.cnb.csic.es:.
4. Executing the Script
Make the script executable and run it:

bash
Copiar
Editar
chmod +x script.py
./script.py
5. Troubleshooting
⚠️ Run the script from the same user/machine that provided the id_rsa.pub.

⚠️ Ensure port 2222 is open. Contact your IT team if needed.

6. Tips
💡 You can use an external HDD — just plug it in and run the script.

💡 The script downloads RAWDATA and Scipion Project separately.

To only copy the Scipion Project, edit the script and add:

css
Copiar
Editar
--exclude data
To only copy the RawData, edit the script and add:

css
Copiar
Editar
--exclude project
How to Download Data Using iRODS
Requirements
Network:

Open outgoing TCP ports: 1247 and 20000–20199

Python:

Python 3 must be installed

Linux Users
Debian-based systems:
bash
Copiar
Editar
apt update
apt install python3
apt install python3-pip
Red Hat-based systems:
bash
Copiar
Editar
dnf check-update
dnf install python3
dnf install python3-pip
Windows Users
Download Python from [python.org](https://www.python.org/downloads/windows/)

Run the installer

✅ Be sure to select “Add python.exe to PATH” before clicking “Install now”

Instructions
Linux
Open a bash terminal and execute the command provided by the facility operator:

bash
Copiar
Editar
curl -sSfL "https://raw.githubusercontent.com/FragmentScreen/fandanGO-cryoem-cnb/main/cryoemcnb/utils/irods_fetch_unix.sh" | bash -s -- --host "hilbert-cuatro.cnb.csic.es" --collection "/cnbZone/home/anonymous/acquisition_name" --ticket "xxxxxxxxxxxxxxx"
Replace /cnbZone/home/anonymous/acquisition_name and xxxxxxxxxxxxxxx with your assigned collection path and ticket.

Windows
Open a PowerShell terminal and run:

powershell
Copiar
Editar
$scriptPath = "$(Get-Location)\irods_fetch_win.ps1";
(Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/FragmentScreen/fandanGO-cryoem-cnb/refs/heads/main/cryoemcnb/utils/irods_fetch_win.ps1").Content | Out-File $scriptPath -Encoding UTF8;
& powershell -ExecutionPolicy Bypass -File $scriptPath --host "hilbert-cuatro.cnb.csic.es" --collection "/cnbZone/home/anonymous/acquisition_name" --ticket "xxxxxxxxxxxxxxx";
Remove-Item $scriptPath
Replace /cnbZone/home/anonymous/acquisition_name and xxxxxxxxxxxxxxx accordingly.

Note
iRODS (Integrated Rule-Oriented Data System) is a scalable, open-source data management system for organizing, sharing, and preserving large datasets, supporting flexible workflows and user-defined rules.

🛠️ If issues arise, check:

Your firewall (open ports)

That Python is properly installed

arduino
Copiar
Editar
