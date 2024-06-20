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