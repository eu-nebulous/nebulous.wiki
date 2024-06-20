# Managing cloud providers

NebulOuS supports two cloud providers: OpenStack and AWS. Below you will find the details on how to register accounts for these cloud providers in NebulOuS so it can deploy applications using them.

## OpenStack

_TBC_

## AWS

### Before you start

NebulOuS can only instantiate machines on AWS that fulfill the following conditions:

1.  Are owned by the account that is used in the cloud definition.
2.  Are tagged with: proactive-list-label:listed-in-proactive.
3.  Are based on an Ubuntu 22.04 image

As a result to make sure that your images can be detected and used in the node candidate creation the following should be done:

1- Create an AMI or copy one from an already existing image based on Ubuntu 22.04 .

1.1- Preferably, if you are creating the image from a running EC2 machine, we advice you to run:

```text
sudo apt-get update
sudo unattended-upgrade -d
```

1.2- In the `/etc/ssh/sshd_config` add the following at the end of the file:

```text
PubkeyAcceptedAlgorithms=+ssh-rsa,ssh-rsa-cert-v01@openssh.com
HostKeyAlgorithms=+ssh-rsa,ssh-rsa-cert-v01@openssh.com
```

1.3- from the running instance save the image following this manual:   
           [https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/tkv-create-ami-from-instance.html](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/tkv-create-ami-from-instance.html)  
2- Either at the creation step or after the image is created, add the tag to the AMI:   

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/56093121-5a17-453b-8ae8-2b20dd813e03)



Please note that if the image should be present in different regions, then it can be copied from one region to another following this manual:   
[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/CopyingAMIs.html#ami-copy-steps](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/CopyingAMIs.html#ami-copy-steps)

**Security groups and open ports**

This version of NebulOuS requires that the cloud provider has all ports open. Make sure that you have a security group with rules that allow inbound and outbound traffic on all ports.

## Registering AWS account:

Step 1: On the mNebulOuS UI, go to the &quot;Resources&quot; section

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/677a1558-ff14-42be-949a-d507a77d6b52)


Step 2: Click the &quot;ADD RESOURCE&quot; button

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/62d68804-735c-42c8-81ee-2aaa4ccd4481)

Step 3: Fill in the resource registration form

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/287e4e8e-ce32-48c7-b725-ff917ce8ed7d)

You must fill the following fields:

*   _Name_: A name for your cloud account. NebulOuS supports multiple cloud accounts from the same or different cloud providers. Choose a name that is descriptive enough.
*   _Platform_: AWS
*   _In General section_:
    *   add Security Group from your aws account (in EC2 Dashboard you can find default security groups or you can create your own)
*   In credentials section
    *   Provide a value for Username and Secret. To obtain these value, go to the section &quot;Access keys&quot; in the &quot;Security credentials&quot; tab of AWS panel. Click &quot;Create access key&quot; on AWS panel to generate a new key, copy its Access key ID (to be used as &quot;Key Pair Name&quot; in NebulOuS) and download the private key (to be used as &quot;Key private key&quot; in NebulOuS)  
    *   ![image](https://github.com/eu-nebulous/nebulous/assets/172278014/2a4c030b-dfb9-4e5a-aa4d-cf0868a722e8)
    *   ![image](https://github.com/eu-nebulous/nebulous/assets/172278014/a37ebfea-6c1a-4f64-817f-021544cf1109)
*   _In SSH Credentials section_
    *   Username (e.g.: ubuntu), Key Pair Name and Key Private Key, you can define them in the &quot;Key pair&quot; section of your AWS account



## Managing edge resources
### Prerequisites

*   _Hardware: A minimum of 2vpcu&#39;s and 2GB of RAM is advised, although the component could possibly run with even less resources._
*   _Networking: The component can be run either through appropriate port-forwarding (and no use of a public IP) or through a combination of public IP and a public port. There is no dependency on a specific port._
*   Software: The component is dockerized, therefore it should be supported on any host that supports Docker containers

### Onboarding process

_Describe the onboarding process with captures of the UI_

The Resource discovery server component is responsible to organize the registration of edge devices and Bring-your-own-nodes (BYONs). It presents a web user interface allowing the registration of a new device, and the visualization of its state. It communicates with the EMS which facilitates the registration process, and reports on the status of each device as its registration progresses.

The Onboarding process first requires the user of the Resource discovery mechanism to login. Assuming that the resource discovery pod is forwarded to localhost:8080\*, the default credentials to login are admin/admin1. Once login is successful, the user is introduced to the following screen:

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/bc5cda1b-636c-4823-8ff2-795eb1b4822f)

From this point, the user should click on &#39;Registration requests&#39;. When clicking on this menu item, the user will be presented with the following screen (it can be observed that the menu appearing in the home screen is minimized on the top right - it is clickable as well)

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/a0d0312c-d42b-44e0-a721-96fba6b878f8)

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/aa170a07-a04c-4742-8595-de39e2289a2a)

Now, the user should click on the green &#39;plus&#39; button, which will bring him/her to the following screen:

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/3b2f4348-c7d9-44f0-8b28-ce8e31f96d46)

The device id and the device name can be filled in using any alphanumeric characters, including slashes/underscores, as long as they are unique (and not the same between themselves).

Fields should be completed with data which is relevant to the device being registered. As of now, only login using username/password is supported. Therefore, the SSH `Public Key` field need not be filled in - the same applies to the `Additional Info` field. Also, the `Device Owner` should now always only be &#39;admin&#39;.

Once all necessary information is completed, the green diskette icon in the center of the screen should be clicked. A message in the screen will notify us that a registration request has been created. From the minimized home screen menu on the top right we click on the deep blue button corresponding to the registration requests status list, and we will be introduced with the following screen:

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/df282a35-97d1-48bb-8d57-8f6c7c2643d4)

The first &#39;Status&#39; assigned to a registration request is &#39;NEW REQUEST&#39;, which is quickly superseded by the &#39;DATA\_COLLECTION\_REQUESTED&#39; status. This involves collecting basic information related to the capabilities of the device. Once this is over, the following screen is presented:<img class="op-uc-image op-uc-image_inline" style="width:743px;" src="/api/v3/attachments/1807/content">

Then, the blue &#39;thumbs-up&#39; button must be manually pressed.

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/c20c6ed1-6353-4432-8dcb-999a906625bb)

Again, the blue &#39;thumbs-up&#39; button must be manually pressed.

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/ed313519-0264-4b9c-8f5c-f0f2653c279a)

The final status before the completion of registration is the &#39;ONBOARDING\_REQUESTED&#39;. During this, important ems utilities are installed on the device. Once this is over, the device registration request will disappear from this list, but the device should be visible either by clicking on the green button of the top-right of the screen (Device Management).

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/21ee273e-0b33-4c05-af9b-bb4fe487c4d8)

_\*For example, this could be achieved with this command: \`kubectl -n nebulous-cd port-forward pod/nebulous-resource-manager-6c8755f5f7-44trl   8080:nebulous-resource-manager:80\`_