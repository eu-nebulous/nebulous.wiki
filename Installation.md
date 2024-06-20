This section describes how to perform a local installation of  NebulOuS core.

# Prerequisites

_**Hardware**_

CPU Requested: 0.65 CPU (650 milliCPUs)  
Memory Requested: 512 MiB  
CPU Limits: 6.0 CPUs  
Memory Limits: 6144 MiB (6 GiB)

_**Operating system**_

_Ubuntu 22.04_

_**Firewall**_

Allow incoming TCP traffic to the following ports:

<figure class="table op-uc-figure_align-center op-uc-figure"><table class="op-uc-table"><tbody><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell"><strong>Port</strong></td><td class="op-uc-p op-uc-table--cell"><strong>Component</strong></td><td class="op-uc-p op-uc-table--cell"><strong>Comments</strong></td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell"><i>30111</i></td><td class="op-uc-p op-uc-table--cell">EMS</td><td class="op-uc-p op-uc-table--cell">EMS web GUI (protocol HTTPS)</td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell"><i>31617</i></td><td class="op-uc-p op-uc-table--cell">EMS</td><td class="op-uc-p op-uc-table--cell">EMS ActiveMQ broker (protocol openwire over TLS)</td></tr><tr class="op-uc-table--row"><td class="op-uc-p op-uc-table--cell"><i>32222</i></td><td class="op-uc-p op-uc-table--cell">EMS</td><td class="op-uc-p op-uc-table--cell">EMS baguette server (protocol SSH)</td></tr></tbody></table></figure>

**Note:** _EMS Helm chart will deploy_ `nebulous-monitoring-public` _service with fixed port bindings:_ `8111:30111/TCP,61617:31617/TCP,2222:32222/TCP`

# Installation steps

Step 1: Update System and Install Dependencies  
Command:

`sudo apt update && sudo apt upgrade -y`  
`sudo apt install curl apt-transport-https -y`

#### Step 2: Install Kubernetes Command Line Tool (kubectl)

Command:

`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`  
`chmod +x kubectl`  
`sudo mv kubectl /usr/local/bin/`

#### Step 3: Install Docker

Command:

`sudo apt install docker.io -y`  
`sudo systemctl start docker`  
`sudo systemctl enable docker`

#### Step 4: Install Minikube

Command:

`curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64`  
`sudo install minikube-linux-amd64 /usr/local/bin/minikube`  
`minikube start --driver=docker`

#### Step 5: Download Nebulous manifests

Command:

`https://drive.google.com/file/d/1zTcFHzqHkflvebHE9es04wA4aL0H45pG/view?usp=drive_link`  
`unzip [Downloaded file]`

#### Step 7: Install Helm

Command:

`curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3`  
`chmod 700 get_helm.sh`  
`./get_helm.sh`

#### Step 8: Install and Configure Flux

Command:

`curl -s https://fluxcd.io/install.sh | sudo bash`  
`. <(flux completion bash)`  
`flux install`  
`flux --version`

#### Step 9: Update Configuration Files

Modify every file in software/nebulous/helm-releases to include:

`spec:`  
 `interval: 5m`  
   
for both GitRepository and HelmRelease configurations.

####   

Step 10: Apply Kubernetes Configurations

for example:  
`kubectl apply -f nebulous/kustomization.yaml`

# Status check/Troubleshooting

_How the user can check that NebulOuS is running fine?_

_How logs can be collected?_