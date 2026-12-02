# Azure-Network-Infrastructure
Azure multi-region network architecture, IP address plan, topology diagrams, and CLI deployment scripts for Winnipeg Canola Exports (WCE).
# Winnipeg Canola Exports (WCE) - Azure Network Infrastructure

This repository contains the network architecture diagram, IP addressing plan, and Azure CLI deployment scripts for Winnipeg Canola Exports' multi-region Azure environment.

## Network Architecture Overview
- **Topology:** Full-mesh VNet peering across 3 Virtual Networks (`10.0.0.0/8` private address space)
- **Regions:** Canada Central (Winnipeg & Shared IT) and Norway East (European Office)
- **Segmentation:** 9 `/24` subnets (3 per VNet) protected by dedicated Network Security Groups (NSGs)

## IP Address Plan

| Virtual Network | Region | Address Space | Subnets | CIDR | NSG |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `v-net-sharing` | Canada Central | `10.0.0.0/16` | `snet-sharing-web`<br>`snet-sharing-mgmt`<br>`snet-sharing-sec` | `10.0.1.0/24`<br>`10.0.2.0/24`<br>`10.0.3.0/24` | `nsg-sharing` |
| `v-net-canada` | Canada Central | `10.1.0.0/16` | `snet-canada-app`<br>`snet-canada-data`<br>`snet-canada-users` | `10.1.1.0/24`<br>`10.1.2.0/24`<br>`10.1.3.0/24` | `nsg-canada` |
| `v-net-europe` | Norway East | `10.2.0.0/16` | `snet-europe-app`<br>`snet-europe-data`<br>`snet-europe-users` | `10.2.1.0/24`<br>`10.2.2.0/24`<br>`10.2.3.0/24` | `nsg-europe` |

## Deployment
1. Update resource group names in `scripts/network-variables.env` to match Section 5.
2. Run `bash scripts/deploy-network.sh` via Azure Cloud Shell or Azure CLI.
# Regions
LOCATION_CA="canadacentral"
LOCATION_EU="norwayeast"

# Resource Groups (Align with Section 5 naming)
RG_SHARING="rg-wce-sharing"
RG_CANADA="rg-wce-canada"
RG_EUROPE="rg-wce-europe"

# Virtual Networks & Address Spaces
VNET_SHARING="v-net-sharing"
VNET_SHARING_CIDR="10.0.0.0/16"

VNET_CANADA="v-net-canada"
VNET_CANADA_CIDR="10.1.0.0/16"

VNET_EUROPE="v-net-europe"
VNET_EUROPE_CIDR="10.2.0.0/16"

# Subnets - Sharing
SNET_SHARING_WEB="snet-sharing-web"
SNET_SHARING_WEB_CIDR="10.0.1.0/24"
SNET_SHARING_MGMT="snet-sharing-mgmt"
SNET_SHARING_MGMT_CIDR="10.0.2.0/24"
SNET_SHARING_SEC="snet-sharing-sec"
SNET_SHARING_SEC_CIDR="10.0.3.0/24"

# Subnets - Canada
SNET_CANADA_APP="snet-canada-app"
SNET_CANADA_APP_CIDR="10.1.1.0/24"
SNET_CANADA_DATA="snet-canada-data"
SNET_CANADA_DATA_CIDR="10.1.2.0/24"
SNET_CANADA_USERS="snet-canada-users"
SNET_CANADA_USERS_CIDR="10.1.3.0/24"

# Subnets - Europe
SNET_EUROPE_APP="snet-europe-app"
SNET_EUROPE_APP_CIDR="10.2.1.0/24"
SNET_EUROPE_DATA="snet-europe-data"
SNET_EUROPE_DATA_CIDR="10.2.2.0/24"
SNET_EUROPE_USERS="snet-europe-users"
SNET_EUROPE_USERS_CIDR="10.2.3.0/24"

# Network Security Groups
NSG_SHARING="nsg-sharing"
NSG_CANADA="nsg-canada"
NSG_EUROPE="nsg-europe"
#!/bin/bash
set -e
source ./network-variables.env

# 1. Create Network Security Groups
az network nsg create -g $RG_SHARING -n $NSG_SHARING -l $LOCATION_CA
az network nsg create -g $RG_CANADA -n $NSG_CANADA -l $LOCATION_CA
az network nsg create -g $RG_EUROPE -n $NSG_EUROPE -l $LOCATION_EU

# 2. Create VNets and Default Subnets
az network vnet create -g $RG_SHARING -n $VNET_SHARING -l $LOCATION_CA \
  --address-prefixes $VNET_SHARING_CIDR \
  --subnet-name $SNET_SHARING_WEB --subnet-prefixes $SNET_SHARING_WEB_CIDR \
  --network-security-group $NSG_SHARING

az network vnet create -g $RG_CANADA -n $VNET_CANADA -l $LOCATION_CA \
  --address-prefixes $VNET_CANADA_CIDR \
  --subnet-name $SNET_CANADA_APP --subnet-prefixes $SNET_CANADA_APP_CIDR \
  --network-security-group $NSG_CANADA

az network vnet create -g $RG_EUROPE -n $VNET_EUROPE -l $LOCATION_EU \
  --address-prefixes $VNET_EUROPE_CIDR \
  --subnet-name $SNET_EUROPE_APP --subnet-prefixes $SNET_EUROPE_APP_CIDR \
  --network-security-group $NSG_EUROPE

# 3. Create Remaining Subnets
az network vnet subnet create -g $RG_SHARING --vnet-name $VNET_SHARING -n $SNET_SHARING_MGMT --address-prefixes $SNET_SHARING_MGMT_CIDR --network-security-group $NSG_SHARING
az network vnet subnet create -g $RG_SHARING --vnet-name $VNET_SHARING -n $SNET_SHARING_SEC --address-prefixes $SNET_SHARING_SEC_CIDR --network-security-group $NSG_SHARING

az network vnet subnet create -g $RG_CANADA --vnet-name $VNET_CANADA -n $SNET_CANADA_DATA --address-prefixes $SNET_CANADA_DATA_CIDR --network-security-group $NSG_CANADA
az network vnet subnet create -g $RG_CANADA --vnet-name $VNET_CANADA -n $SNET_CANADA_USERS --address-prefixes $SNET_CANADA_USERS_CIDR --network-security-group $NSG_CANADA

az network vnet subnet create -g $RG_EUROPE --vnet-name $VNET_EUROPE -n $SNET_EUROPE_DATA --address-prefixes $SNET_EUROPE_DATA_CIDR --network-security-group $NSG_EUROPE
az network vnet subnet create -g $RG_EUROPE --vnet-name $VNET_EUROPE -n $SNET_EUROPE_USERS --address-prefixes $SNET_EUROPE_USERS_CIDR --network-security-group $NSG_EUROPE

# 4. Configure Full-Mesh Bidirectional VNet Peering
SHARING_ID=$(az network vnet show -g $RG_SHARING -n $VNET_SHARING --query id -o tsv)
CANADA_ID=$(az network vnet show -g $RG_CANADA -n $VNET_CANADA --query id -o tsv)
EUROPE_ID=$(az network vnet show -g $RG_EUROPE -n $VNET_EUROPE --query id -o tsv)

# Sharing <-> Canada
az network vnet peering create -g $RG_SHARING -n peer-sharing-to-canada --vnet-name $VNET_SHARING --remote-vnet $CANADA_ID --allow-vnet-access
az network vnet peering create -g $RG_CANADA -n peer-canada-to-sharing --vnet-name $VNET_CANADA --remote-vnet $SHARING_ID --allow-vnet-access

# Sharing <-> Europe
az network vnet peering create -g $RG_SHARING -n peer-sharing-to-europe --vnet-name $VNET_SHARING --remote-vnet $EUROPE_ID --allow-vnet-access
az network vnet peering create -g $RG_EUROPE -n peer-europe-to-sharing --vnet-name $VNET_EUROPE --remote-vnet $SHARING_ID --allow-vnet-access

# Canada <-> Europe
az network vnet peering create -g $RG_CANADA -n peer-canada-to-europe --vnet-name $VNET_CANADA --remote-vnet $EUROPE_ID --allow-vnet-access
az network vnet peering create -g $RG_EUROPE -n peer-europe-to-canada --vnet-name $VNET_EUROPE --remote-vnet $CANADA_ID --allow-vnet-access
