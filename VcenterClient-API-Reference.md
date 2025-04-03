# VcenterClient API Reference

## VM Management

### Basic VM Operations
- **getVmList(array $requestBody = [])** - Returns a list of virtual machines with optional filtering
- **getVmInfo(string $vmId)** - Get detailed information about a specific VM
- **deleteVm(string $vmId)** - Delete a virtual machine
- **cloneVm(array $requestBody)** - Clone an existing VM with specified parameters

### VM Power Operations
- **startPower(string $vmId)** - Power on a VM
- **stopPower(string $vmId)** - Power off a VM
- **resetPower(string $vmId)** - Reset a VM
- **suspendPower(string $vmId)** - Suspend a VM
- **rebootGuestPower(string $vmId)** - Reboot the guest OS
- **shutdownGuestPower(string $vmId)** - Shut down the guest OS
- **getGuestPower(string $vmId)** - Get the power state of the guest OS

### Hardware Management

#### CPU
- **updateHardwareCpu(string $vmId, int $coresPerSocket, int $count, bool $hotAddEnabled, bool $hotRemoveEnabled)** - Update CPU configuration

#### Memory
- **updateHardwareMemory(string $vmId, int $size, bool $hotAddEnabled)** - Update memory configuration

#### Disk Operations
- **createHardwareDisk(string $vmId, array $body)** - Add a new disk to a VM
- **detachHardwareDisk(string $vmId, int $diskKey)** - Remove a disk from a VM
- **addDisk(string $vmId, int $capacityInKB, int $unitNumber, bool $isHdd, string $name)** - Add a new disk with specific parameters
- **editDisk(string $vmId, array $params)** - Modify disk properties
- **deleteDisk(string $vmId, string $diskKey, bool $deleteFile, int $capacityInKB, int $controllerKey)** - Delete a disk

#### Network Operations
- **deleteHardwareEthernet(string $vmId, int $nicKey)** - Remove a network adapter
- **addNetwork(string $vmId, int $unitNumber, string $portgroupKey, string $switchUuid)** - Add a network adapter
- **editNetwork(string $vmId, string $portgroupKey, string $switchUuid, string $macAddress, int $key, string $addressType, bool $forceConnected, bool $startConnected, bool $connected)** - Modify network adapter settings

#### CD/DVD Operations
- **mountIso(string $vmId, string $fileName, int $key, int $controllerKey, string $datastore)** - Mount an ISO to a VM
- **unmountIso(string $vmId, int $key, int $controllerKey)** - Unmount an ISO from a VM
- **mountToolsInstaller(string $vmId)** - Mount VMware Tools installer
- **unmountToolsInstaller(string $vmId)** - Unmount VMware Tools installer

#### Storage Controllers
- **addSasController(string $vmId)** - Add a SAS controller to a VM

### VM Configuration
- **reconfigVmTask(string $vmId, array $requestBody)** - Reconfigure VM settings
- **createFolder(string $parentFolder, string $name)** - Create a folder for organizing VMs
- **deleteFolder(string $folderId)** - Delete a folder
- **acquireTicket(string $vmId, string $ticketType)** - Generate a ticket for console access
- **consolidateVmDisks(string $vmId)** - Consolidate VM disks

## Persistent Storage Operations
- **addPersistantDisk(string $vmId, string $blockStoragePath, int $capacityInKB, int $unitNumber, int $controllerKey)** - Add persistent storage to a VM

## Image and Media Operations
- **mountImage(string $vmId, string $libraryItem)** - Mount an ISO image from content library
- **unmountImage(string $vmId, string $cdRom)** - Unmount an ISO image

## Network Operations
- **getNetworkList(array $requestBody = [])** - Get a list of networks with optional filtering
- **getNetworksBySwitchIds(array $switchIds, $pathSet)** - Get networks associated with specific switches
- **changeDVPortgroupSpeed(string $distributedVirtualPortgroupId, string $configVersion, int $speed)** - Change network speed settings

## Guest OS Operations
- **initiateFileTransferToGuest(string $username, string $password, string $vmId, ?string $localFilePath, string $guestFilePath, array $params, string $data)** - Transfer a file to guest OS
- **createTemporaryDirectoryInGuest(string $username, string $password, string $vmId, string $directoryPath, string $prefix, string $sufix)** - Create a temporary directory in guest OS
- **makeDirectoryInGuest(string $username, string $password, string $vmId, string $directoryPath, bool $createParentDirectories)** - Create a directory in guest OS
- **listFilesInGuest(string $username, string $password, string $vmId, string $filePath, int $index, int $maxResults, ?string $matchPattern)** - List files in guest OS
- **deleteDirectoryInGuest(string $username, string $password, string $vmId, string $directoryPath)** - Delete a directory in guest OS
- **deleteFileInGuest(string $username, string $password, string $vmId, string $filePath)** - Delete a file in guest OS
- **startProgramInGuest(string $username, string $password, string $vmId, string $filePath, string $program)** - Run a program in guest OS
- **validateCredentialsInGuest(string $username, string $password, string $vmId)** - Validate login credentials
- **getListProcessInGuest(string $username, string $password, string $vmId)** - List running processes in guest OS

## Snapshot Management
- **createSnapshot(string $vmId, string $name, ?string $description, bool $memory, bool $quiesce)** - Create a VM snapshot
- **revertSnapshot(string $snapshopId)** - Revert to a snapshot
- **removeSnapshot(string $snapshopId, bool $removeChildren, bool $consolidate)** - Delete a snapshot

## Template and Deployment
- **deployLibraryItem(string $ovfLibraryItemId, array $data)** - Deploy a VM from OVF template in library

## Cluster Management
- **reconfigureComputeResource(string $clusterComputerResourceId, string $name, array $vmIds, bool $isAntiAffinity)** - Configure compute resource settings
- **findRulesForVm(string $vmId, string $clusterComputerResource)** - Find cluster rules for a VM

## Tags and Metadata
- **listAttachedTagsTagAssociation(string $vmId)** - List tags attached to a VM
- **atachTagAssociation(string $vmId, string $tagId)** - Attach a tag to a VM
- **detachTagAssociation(string $vmId, string $tagId)** - Detach a tag from a VM

## Folders and Organization
- **getFoldersList(array $requestBody = [])** - Get a list of folders

## Inventory and Information
- **getObjectInfo(string $objectId, string $objectType, string $pathSet)** - Get information about an inventory object
- **getAllVms(string $vmFolder, $pathSet)** - Get all VMs in a folder
- **getTaskInfo(string $taskId, string $pathSet)** - Get information about a task
- **getClusterComputeResourceInfo(string $clusterComputeResourceId, string $pathSet)** - Get cluster compute resource information
- **getDatastoreInfo(string $datastore, string $pathSet)** - Get datastore information
- **getResourcePoolInfo(?string $resourcePoolId, string $pathSet)** - Get resource pool information
- **getDistributedVirtualPortgroupInfo(string $distributedVirtualPortgroupId, string $pathSet)** - Get distributed virtual port group information
- **getSnapshotInfo(string $taskId, string $pathSet)** - Get snapshot information

## Monitoring and Performance
- **queryPerf(string $objectId, ?string $startTime, ?string $endTime, int $intervalId, ?int $maxSample, array $metricIds, string $entity)** - Query performance metrics
- **fetchSystemEventLog(string $vmId)** - Fetch system event logs for a VM
- **createTaskCollectorForVm(string $vmId)** - Create a task collector for a VM
- **destroyTaskCollector(string $taskCollectorId)** - Destroy a task collector