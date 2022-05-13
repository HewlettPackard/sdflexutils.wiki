'''Welcome to the sdflex-ironic-driver and sflexutils wik!'''

'''sdflexutils''' is a library for interfacing and managing HPE Superdome Flex Servers. This library is used by OpenStack Ironic hardware type '''sdflex-redfish''' for managing Superdome Flex Servers in OpenStack Ironic environment. This hardware type is provided by ‘[https://support.hpe.com/hpsc/doc/public/display?docId=a00038168en_us sdflex-ironic-driver.’].

'''sdflexutils''' library can also be used independently (without OpenStack Ironic) to perform the following tasks remotely on the Superdome Flex systems.

* Insert Virtual media
* Eject Virtual media
* Power operations 
* Boot device setting (pxe, hdd, cd, etc..)
* Enable / Disable Secure boot 
* Configure Directed LAN boot 
* Configure UEFI HTTP boot 
* BIOS settings
* Complex Firmware update

== Installing sdflexutils ==

Install sdflexutils PyPI module:
 pip3 install sdflexutils

== Prerequisites ==

For inserting virtual media, images should be hosted either on NFS server or CIFS server 

== Usage Examples==

For interfacing with the Superdome Flex Server, use SDFlexClient object:

=== 1. Insert virtual media with NFS protocol ===

 >>> from sdflexutils import client
 >>> sdflex_client = client.SDFlexClient('10.10.1.57', 'Administrator', 'password', 'redfish/v1/Systems/Partition0')
 >>> data = {'remote_image_share_type': 'nfs'}
 >>> client_obj.insert_vmedia("nfs://10.10.1.20/home/ubuntu/nfsfolder/bp-SuperdomeFlex-2021-10-04-00.iso", "cd0", data)
Snippets from the redfish response 
 "Image": "nfs://10.10.1.20/home/ubuntu/nfsfolder/bp-SuperdomeFlex-2021-10-04-00.iso"
 "Inserted": true
 "TransferProtocolType": "NFS"
 "Id": "CD0" 
'''NOTE: '''<br>
In client.SDFlexClient, IP is Superdome Flex RMC IP address and  Partition0 is Superdome Flex nPar partition ID
In client_obj.insert_vmedia, IP in the image url is NFS server IP address and cd0 is the target device  

=== 2. Insert virtual media with CIFS protocol ===
 >>> from sdflexutils import client
 >>> sdflex_client = client.SDFlexClient('10.10.1.57', 'Administrator', 'password', 'redfish/v1/Systems/Partition0')
 >>> data = {'remote_image_user_name': 'guest', 'remote_image_user_password': 'guest', 'remote_image_share_type': 'cifs'}
 >>> client_obj.insert_vmedia("cifs://10.10.1.20/home/ubuntu/cifsfolder/bp-SuperdomeFlex-2021-10-04-00.iso", "cd0", data)
Snippets from the redfish response<br>
 "Image": "cifs://10.10.1.20/home/ubuntu/cifsfolder/bp-SuperdomeFlex-2021-10-04-00.iso"
 "Inserted": true
 "TransferProtocolType": "CIFS"
 "Id": "CD0" 
'''NOTE: '''<br>

In client.SDFlexClient, IP is Superdome Flex RMC IP address and Partition0 is Superdome Flex nPar partition ID<br>
In client_obj.insert_vmedia, IP in the image url is CIFS server IP address and cd0 is the target device<br>
In data, remote_image_user_name is to be set with cifs user name and remote_image_user_password is cifs user password<br>

3. Eject virtual media
 >>> from sdflexutils import client
 >>> sdflex_client = client.SDFlexClient('10.10.1.57', 'Administrator', 'password', 'redfish/v1/Systems/Partition0')
 >>> client_obj.eject_vmedia("cd0")

Snippets from the redfish response<br> 
 "Image": null
 "Inserted": false
 "TransferMethod": null
 "Id": "CD0" 

=== 3. Get host power status ===
 >>> from sdflexutils import client
 >>> sdflex_client = client.SDFlexClient('10.10.1.57', 'Administrator', 'password', 'redfish/v1/Systems/Partition0')
 >>> sdflex_client.get_host_power_status()
Response
 'OFF'

