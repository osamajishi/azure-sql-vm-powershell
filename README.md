# Deploying SQL Server on an Azure Virtual Machine with PowerShell

## Objective

Use Azure PowerShell to deploy networking resources and a Windows Server 2022 virtual machine with SQL Server 2022 in East US, then verify the database engine in SQL Server Management Studio.

## Resources Created

- Virtual machine `mySqlVM`, Standard_B2s, Windows Server 2022 with SQL Server 2022 Developer edition, East US
- Virtual network `myVnet`, `10.0.0.0/16`, with subnet `mySubnet`, `10.0.0.0/24`
- Public IP address `myPublicIP`, static Standard IPv4
- Network security group `myNetworkSecurityGroup` with inbound RDP and SQL Server rules
- Network interface `myNIC`
- OS disk `mySqlVM_OSDisk`, Standard SSD
- ARM template `template.json` at the repository root

## Implementation

### 1. Create the virtual network and public IP address

Defined the deployment variables in Azure PowerShell, created virtual network `myVnet` with subnet `mySubnet`, and created static public IP address `myPublicIP`.

![Create virtual network and public IP address](images/01-create-virtual-network-and-public-ip.png)

### 2. Configure the network security group

Created `myNetworkSecurityGroup` with rule `Allow-RDP` at priority 1000 for TCP port 3389 and rule `Allow-SQL` at priority 1001 for TCP port 1433, then applied the rules.

![Configure network security group](images/02-configure-network-security-group.png)

### 3. Create the network interface

Created network interface `myNIC` bound to `mySubnet`, `myPublicIP`, and `myNetworkSecurityGroup`.

![Create network interface](images/03-create-network-interface.png)

### 4. Deploy the SQL Server virtual machine

Built the virtual machine configuration with size Standard_B2s, the MicrosoftSQLServer `sql2022-ws2022` image with SKU `SQLDEV-GEN2`, network interface `myNIC`, and a Standard SSD OS disk, then deployed `mySqlVM`.

![Deploy SQL Server virtual machine](images/04-deploy-sql-server-virtual-machine.png)

### 5. Review the deployed resources

Reviewed the resource group to confirm the network security group, network interface, public IP address, virtual machine, disk, and virtual network in East US.

![Resource group resources](images/05-resource-group-resources.png)

## Validation

Connected to `mySqlVM` over Remote Desktop, opened SQL Server Management Studio, and connected to the local SQL Server 2022 database engine instance, confirming the Databases, Security, and Server Objects nodes.

![Verify SQL Server Management Studio](images/06-verify-sql-server-management-studio.png)

## Key Learnings

- Deploying Azure networking resources with PowerShell
- Network security group rules for RDP and SQL Server traffic
- Marketplace images for SQL Server on Windows Server
- Building and deploying a virtual machine configuration with Azure PowerShell
- Verifying a database engine in SQL Server Management Studio
