# Prerequisites

*   _Hardware: A minimum of 2vpcu&#39;s and 2GB of RAM is advised, although the component could possibly run with even less resources._
*   _Networking: The component can be run either through appropriate port-forwarding (and no use of a public IP) or through a combination of public IP and a public port. There is no dependency on a specific port._
*   Software: The component is dockerized, therefore it should be supported on any host that supports Docker containers

# Onboarding process

_Describe the onboarding process with captures of the UI_

The Resource discovery server component is responsible to organize the registration of edge devices and Bring-your-own-nodes (BYONs). It presents a web user interface allowing the registration of a new device, and the visualization of its state. It communicates with the EMS which facilitates the registration process, and reports on the status of each device as its registration progresses.

The Onboarding process first requires the user of the Resource discovery mechanism to login. Assuming that the resource discovery pod is forwarded to localhost:8080\*, the default credentials to login are admin/admin1. Once login is successful, the user is introduced to the following screen:

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/24c03fdf-5b45-4b5a-80f4-5e972a2d0292)


From this point, the user should click on &#39;Registration requests&#39;. When clicking on this menu item, the user will be presented with the following screen (it can be observed that the menu appearing in the home screen is minimized on the top right - it is clickable as well)

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/e96ff0de-4ef1-4ace-b7c9-01a43d4ba9f6)
Now, the user should click on the green &#39;plus&#39; button, which will bring him/her to the following screen:

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/5d4b058a-04e8-419a-b5c3-240bd74bcc1d)
The device id and the device name can be filled in using any alphanumeric characters, including slashes/underscores, as long as they are unique (and not the same between themselves).

Fields should be completed with data which is relevant to the device being registered. As of now, only login using username/password is supported. Therefore, the SSH `Public Key` field need not be filled in - the same applies to the `Additional Info` field. Also, the `Device Owner` should now always only be &#39;admin&#39;.

Once all necessary information is completed, the green diskette icon in the center of the screen should be clicked. A message in the screen will notify us that a registration request has been created. From the minimized home screen menu on the top right we click on the deep blue button corresponding to the registration requests status list, and we will be introduced with the following screen:

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/83427e56-914f-4391-9988-587faf6b5100)
The first &#39;Status&#39; assigned to a registration request is &#39;NEW REQUEST&#39;, which is quickly superseded by the &#39;DATA\_COLLECTION\_REQUESTED&#39; status. This involves collecting basic information related to the capabilities of the device. Once this is over, the following screen is presented:
![image](https://github.com/eu-nebulous/nebulous/assets/172278014/59f93700-9c0f-44f5-8225-9cb6fdbf9c04)


Then, the blue &#39;thumbs-up&#39; button must be manually pressed.

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/73fa8749-4ccd-4a1f-bc26-863f5507ff3a)
Again, the blue &#39;thumbs-up&#39; button must be manually pressed.

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/7a4a299b-e8dd-4575-af29-5de718cf2e0c)
The final status before the completion of registration is the &#39;ONBOARDING\_REQUESTED&#39;. During this, important ems utilities are installed on the device. Once this is over, the device registration request will disappear from this list, but the device should be visible either by clicking on the green button of the top-right of the screen (Device Management).

![image](https://github.com/eu-nebulous/nebulous/assets/172278014/9673978b-45f9-4658-aa4f-28386e1a08a6)
_\*For example, this could be achieved with this command: \`kubectl -n nebulous-cd port-forward pod/nebulous-resource-manager-6c8755f5f7-44trl   8080:nebulous-resource-manager:80\`_