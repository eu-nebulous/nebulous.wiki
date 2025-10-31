# Managing Resources

NebulOuS brokers resources across the cloud continuum, from edge devices to public and private cloud offerings. The system dynamically provisions and decommissions computing nodes based on application requirements and SLOs throughout an application's lifecycle.

## Types of Resources

NebulOuS manages two main resource categories:

- **Cloud Providers**: Automatic VM provisioning and management on cloud platforms (OpenStack, AWS). NebulOuS creates VMs when needed and decommissions them when no longer required.

- **Edge Devices**: Management of edge computing nodes and Bring-Your-Own-Nodes (BYONs) for low-latency and remote deployments.

## Resource Registration

To use NebulOuS resource management, administrators must register their resources:

- **[Managing Cloud Providers](https://github.com/eu-nebulous/nebulous/wiki/2.1-Managing-cloud-providers.md)**: Register and configure OpenStack and AWS cloud accounts.

- **[Managing Edge Resources](https://github.com/eu-nebulous/nebulous/wiki/2.2-Managing-edge-resources.md)**: Onboard edge devices and BYONs through the Resource Discovery Server.