# GrowQuest

**Grow digital plants, earn GREEN tokens, and explore how a blockchain game fits together.**

GrowQuest is a plant-themed game prototype for people interested in collectible digital plants and on-chain rewards. Its smart contracts let players mint plants with different rarities, lock them to earn tokens and experience, and use tokens to help plants grow. The web interface is currently a starter screen, so the project is best explored through its contracts and development tools.

## What the contracts do

- **Collect plants:** Mint one plant NFT or a batch of ten. Each plant has a rarity, level, and experience balance.
- **Earn rewards:** Lock a plant for a selected period, then claim GREEN tokens and experience when the period ends. Rewards vary by rarity and lock duration.
- **Grow or redeem plants:** Feed plants with GREEN to add experience. The contracts also define leveling up and burning plants for token rewards; these flows depend on contract roles and funding being configured correctly.
- **Show progress:** NFT metadata includes the plant's rarity and level, with an image URI that an administrator can set for each rarity and level group.

## Tech stack

![Solidity smart contracts](https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white) ![Hardhat development tools](https://img.shields.io/badge/Hardhat-FFF100?logo=hardhat&logoColor=black) ![OpenZeppelin contracts](https://img.shields.io/badge/OpenZeppelin-4E5EE4?logo=openzeppelin&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-149ECA?logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)

| Technology | Role |
| --- | --- |
| Solidity and OpenZeppelin | ERC-20 token, ERC-721 plants, access control, and staking contracts |
| Hardhat, ethers, and TypeScript | Contract compilation, deployment scripts, and tests |
| React and Vite | Frontend scaffold |

## Project layout

| Path | Purpose |
| --- | --- |
| [`contracts/GREENToken.sol`](contracts/GREENToken.sol) | GREEN reward token |
| [`contracts/GrowQuestNFT.sol`](contracts/GrowQuestNFT.sol) | Plant NFTs, rarity, levels, and metadata |
| [`contracts/StakingVault.sol`](contracts/StakingVault.sol) | Plant lock periods and rewards |
| [`contracts/GrowthUtility.sol`](contracts/GrowthUtility.sol) | Feeding, leveling, and burning plants |
| [`scripts/`](scripts/) | Individual contract deployment scripts |
| [`test/`](test/) | Contract tests |
| [`frontend/`](frontend/) | React frontend scaffold |

## Local setup

You need Node.js and npm. From the repository root:

```bash
npm ci
npm run compile
```

Hardhat is configured for local development and Base Sepolia. The individual deployment scripts are in [`scripts/`](scripts/), and the repository has [draft deployment notes](scripts/utils/deploy-order.txt). A Base Sepolia deployment requires a `PRIVATE_KEY` in a root `.env` file, contract addresses for later scripts, and role grants after deployment. Keep private keys out of version control.

## Current status

This is an in-progress prototype, not a ready-to-play web app. The frontend currently renders only a heading and imports an undeclared `react-router-dom` dependency. The tests target older contract APIs, and `GrowthUtility` calls NFT getters that the current NFT contract does not expose. The root `npm run deploy` script also points to a missing file. These gaps need to be resolved before the complete mint-to-reward flow can be used or the test suite can serve as a reliable check.

## License

The repository is licensed under MIT.
