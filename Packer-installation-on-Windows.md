Step 1: Install Packer
For Windows:

	1. Download Packer:
		○ Go to the Packer releases page [Install | Packer | HashiCorp Developer](https://developer.hashicorp.com/packer/install#windows)
		○ Download the appropriate zip file for Windows.
		
	2. Extract the Zip File:
		○ Extract the zip file to a directory of your choice. For example C:\Packer\packer.exe
		
	3. Add Packer to the System PATH:
		○ Go to System Properties > Advanced > "Environment Variables" 

		○ Add "**C:\packer**" to the "**Path**" variable
		○ Add "**packer**" as a system variable with the path "**C:\Packer\packer.exe**" 
	
	4. Verify the Installation:
		○ Open a new Command Prompt or PowerShell window.
		○ Run packer -v to verify that Packer is installed and available in your PATH.

