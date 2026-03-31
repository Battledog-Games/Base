# Battledog Games Base

A blockchain-based NFT gaming ecosystem built on Base network featuring competitive gameplay, token economics, and proof-of-play mechanics.

## Overview

Battledog Games is a decentralized gaming platform where players mint NFT characters, engage in strategic battles, and earn rewards through gameplay. The project implements a comprehensive tokenomics system with the GAME token and multiple smart contracts managing different aspects of the game economy.

## Architecture

### Smart Contracts

#### Battledogs.sol
The core NFT contract implementing ERC721 standard with game mechanics:
- NFT minting and character creation
- Attack and defense systems
- Battle mechanics (Assault and Debilitate)
- Level progression system
- Reward distribution
- Blacklist management

#### Game.sol
ERC20 token contract for the GAME token:
- Mintable token with max supply cap
- Burn mechanism for deflationary economics
- Tax distribution system
- Pause functionality for emergency control

#### Harvester.sol
Staking and rewards distribution contract:
- GAME token staking mechanism
- Era-based reward calculation
- Time-locked withdrawals
- Tax and replenishment systems
- Blacklist protection

#### Proof-Of-Play.sol
Mining rewards contract based on gameplay activity:
- Reward calculation based on player stats
- Time-locked claims
- Bonus multipliers for different activities
- Integration with Battledogs NFT contract

#### ERC20.sol
Custom ERC20 implementation with:
- Transfer tax mechanism
- Fee exclusion system
- Multi-wallet tax distribution

## Features

### Gameplay Mechanics
- NFT character minting with customizable names
- Attack and defense stat management
- Two battle modes: Assault and Debilitate
- Level progression system requiring wins
- Daily battle limits with reset mechanism
- 24-hour cooldown between battles with same opponent

### Economic System
- GAME token for in-game transactions
- Staking rewards through Harvester contract
- Proof-of-play mining rewards
- Burn mechanisms for deflationary pressure
- Multi-tier tax distribution

### Security Features
- ReentrancyGuard protection on critical functions
- Blacklist system for malicious actors
- Pause mechanism for emergency situations
- Guard role for administrative functions
- Time-locked withdrawals

## Technical Stack

- Solidity ^0.8.17
- OpenZeppelin Contracts
- ABDK Math Libraries
- ERC721 Enumerable
- ERC20 Standard

## Prerequisites

- Node.js >= 14.0.0
- Hardhat or Foundry
- Solidity compiler 0.8.17+

## Installation

```bash
git clone https://github.com/yourusername/Battledog-Games-Base.git
cd Battledog-Games-Base
npm install
```

## Deployment

The contracts should be deployed in the following order:

1. Deploy Game.sol (GAME token)
2. Deploy Battledogs.sol with GAME token address
3. Deploy Harvester.sol with GAME and payment token addresses
4. Deploy Proof-Of-Play.sol with GAME and Battledogs addresses
5. Configure contract addresses and permissions

## Contract Interactions

### Minting an NFT
```solidity
function mint(string memory _name) public payable
```

### Activating NFT
```solidity
function activateNFT(uint256 _tokenId) public payable
```

### Battle Functions
```solidity
function Assault(uint256 attackerId, uint256 defenderId) public payable
function Debilitate(uint256 attackerId, uint256 defenderId) public payable
```

### Staking
```solidity
function addGAME(uint256 _amount) public
function withdrawGAME() public
function claim() public
```

### Mining
```solidity
function mineGAME(uint256[] calldata _nfts) public
```

## Game Parameters

### Battledogs Contract
- Mint Fee: 0.00001 ETH
- Required Amount: 2,000,000 GAME tokens
- Activating Amount: 20,000,000 GAME tokens
- Daily Battle Limit: 1000 per NFT
- Battle Cooldown: 24 hours

### Harvester Contract
- Era Length: 86400 seconds (24 hours)
- Time Lock: 604800 seconds (7 days)
- Duration: 604800 seconds (7 days)

### Proof-Of-Play Contract
- Time Lock: 604800 seconds (7 days)
- Base Multiplier: 10

## Security Considerations

- All state-changing functions use ReentrancyGuard
- Critical functions restricted to owner or guard roles
- Blacklist mechanism to prevent abuse
- Time locks on withdrawals and claims
- Pause functionality for emergency situations

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Security

For security concerns, please review [SECURITY.md](SECURITY.md) and follow responsible disclosure practices.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Authors

- 0xSorcerer
- Battousai Nakamoto
- Dark-Viper

## Contact

- Twitter: [@0xSorcerers](https://twitter.com/0xSorcerers)
- GitHub: [Dark-Viper](https://github.com/Dark-Viper)
- Telegram: [@Oxsorcerer](https://t.me/Oxsorcerer)
- Telegram: [@battousainakamoto](https://t.me/battousainakamoto)
- Telegram: [@darcViper](https://t.me/darcViper)

## Acknowledgments

- OpenZeppelin for secure contract implementations
- ABDK for mathematical libraries
- Base network for deployment infrastructure
