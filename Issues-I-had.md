### 1. How to use an existing resource group with Packer on Azure?
Use **build_resource_group_name** tag and remove **location** tag.

Example:
> https://github.com/vineetps/packer/blob/master/azure/windows.json

### 2. How to pass variables through CLI?
Use **-var '<key>=<value>'** or if using a file, **-var-file=<file/path.json>**

Example:
> `$ packer build -var "access_key=abcabcabc" main.json`
> `$ packer build -var-file="/path/to/variable.json" main.json`

### 3. How to use **user** and **env** variables?

Example:
> https://github.com/vineetps/packer/blob/master/azure/windows.json