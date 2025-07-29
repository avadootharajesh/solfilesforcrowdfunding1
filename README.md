# Crowdfunding DApp Smart Contracts

This repository contains Solidity smart contracts implementing a decentralized crowdfunding platform.  
Built as a part of my journey to learn Solidity, blockchain development, and smart contract deployment using **thirdweb**.

---

## Overview

The project consists of two main contracts:

### 1. `CrowdfundingFactory`

- Acts as a factory to create and manage multiple crowdfunding campaigns.
- Keeps track of all campaigns and allows users to create new campaigns.
- Provides functions to get all campaigns or campaigns created by a specific user.
- Includes a pause mechanism controlled by the factory owner.

### 2. `Crowdfunding`

- Represents an individual crowdfunding campaign.
- Stores campaign details like name, description, funding goal, deadline, and owner.
- Supports multiple funding tiers with fixed contribution amounts.
- Tracks backers and their contributions per tier.
- Includes campaign states: Active, Successful, or Failed.
- Allows funding, refunds (if failed), and withdrawals (if successful).
- Supports adding/removing tiers, pausing, and extending the campaign deadline.

---

## Features

- **Factory pattern** for easy deployment of multiple campaigns.
- Tiered funding system allowing backers to choose contribution levels.
- Automated campaign state updates based on deadlines and funding goals.
- Secure owner-only functions for administrative tasks.
- Pause functionality for emergency stops.
- Fully compatible with **thirdweb** SDK for deployment and frontend integration.

---

## Tech Stack

- Solidity 0.8.x
- thirdweb SDK for deployment and contract interactions
- Ethereum-compatible blockchain (e.g., Sepolia testnet)

---

## Usage

1. Deploy the `CrowdfundingFactory` contract.
2. Use the factory contract to create new `Crowdfunding` campaigns by specifying:
   - Campaign name
   - Description
   - Funding goal (in wei)
   - Duration (in days)
3. Backers can fund campaigns by selecting funding tiers.
4. Campaign owner can manage tiers, withdraw funds if successful, or allow refunds if failed.

---

## Learning Outcomes

- Writing modular, upgradeable Solidity contracts.
- Managing complex data structures like mappings and nested structs.
- Implementing factory design patterns.
- Handling state transitions and modifiers for access control.
- Integrating smart contracts with thirdweb tooling for deployment and frontend interaction.

---

## License

This project is licensed under the MIT License.

---

## Contact

Created by [Your Name]. Feel free to open issues or contribute!

---

## Acknowledgments

- Built using the [thirdweb](https://thirdweb.com) SDK.
- Inspired by various Solidity tutorials and community examples.
