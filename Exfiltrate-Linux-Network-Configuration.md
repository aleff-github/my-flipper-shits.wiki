# Documentation

This DuckyScript code can be used to exfiltrate network configuration files from a Linux system and upload them to Dropbox.

## Script Information

* **Title**: Exfiltrate Linux Network Configuration
* **Author**: Aleff
* **Version**: 1.0
* **Category**: Exfiltration, Execution
* **Target**: Linux

## Requirements
- Internet Connection
- Dropbox Account
- DROPBOX_ACCESS_TOKEN
## Usage 
1. Set the `DROPBOX_ACCESS_TOKEN` variable with your Dropbox access token.
2. Run the code on a Linux system. 
3. The code will collect network configuration files using `nmcli` and create a temporary folder to store them.
4. The folder will be zipped and uploaded to Dropbox using the access token specified in step 1.
5. The temporary folder and zip file will be deleted from the Linux system.
## Code Explanation

The code is divided into several parts, each responsible for a specific task.
### Setting the Access Token

The access token is set using the `DEFINE` command followed by the `ACCESS_TOKEN` variable name and the token value as a string.
### Creating Temporary Folder and Zip File

A temporary folder is created using the `mktemp` command and stored in the `TMP_FOLDER_PATH` variable.

A random name is generated and used to create a zip file using the `zip` command.
### Collecting Network Configuration Files

The `nmcli` command is used to collect network configuration files. The files are saved to the temporary folder using `>`.
### Uploading to Dropbox

The `curl` command is used to upload the zip file to Dropbox. The Dropbox API endpoint, access token, and file path are specified in the `DROPBOX_API_CONST`, `ACCESS_TOKEN`, and `DROPBOX_FOLDER` variables respectively.
### Cleaning Up

The `rm` command is used to delete the temporary folder and zip file after the upload is complete.
## Disclaimer

This code is for educational purposes only. Use it at your own risk. The author is not responsible for any damages caused by the use or misuse of this code.
