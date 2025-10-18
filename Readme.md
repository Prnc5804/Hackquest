[12:21 pm, 18/10/2025] Prince: // SPDX-License-Identifier: MIT
// OpenZeppelin Contracts (last updated v5.4.0) (token/ERC20/ERC20.sol)

pragma solidity ^0.8.20;

import {IERC20} from "./IERC20.sol";
import {IERC20Metadata} from "./extensions/IERC20Metadata.sol";
import {Context} from "../../utils/Context.sol";
import {IERC20Errors} from "../../interfaces/draft-IERC6093.sol";

/**
 * @dev Implementation of the {IERC20} interface.
 *
 * This implementation is agnostic to the way tokens are created. This means
 * that a supply mechanism has to be added in a derived contract using {_mint}.
 *
 * TIP: For a detailed writeup see our guide
 * https://forum.openzeppelin.com/t/how-to-implement-erc20-supply-mechanisms/226[How
 * to implement supply mechanisms].
 *
 * The default value of {decimals}…
[12:21 pm, 18/10/2025] Prince: https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC20/ERC20.sol
[12:34 pm, 18/10/2025] Prince: // SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyToken is ERC20 {
    constructor(string memory name, string memory symbol, uint256 initialSupply) ERC20(name, symbol) {
        _mint(msg.sender, initialSupply);
    }
}
[12:45 pm, 18/10/2025] Prince: # 💠 Flow ERC20 Token

## 🧩 Project Overview
This project implements a basic *ERC20 token* deployed on the *Flow EVM Testnet*.  
The token follows the standard ERC20 specification, enabling users to *transfer tokens, **check balances, and **manage allowances* securely.

The goal of this project is to demonstrate how to deploy and interact with Ethereum-compatible smart contracts on the *Flow EVM*, leveraging its speed, low fees, and scalability.

---

## 🌐 Network Details
- *Network:* Flow EVM Testnet  
- *Contract Address:* 
0x83657f38023cf866879fa72B92b2860E26cc1966  
- *Token Standard:* ERC20  
- *Compiler Version:* Solidity ^0.8.20  

---

## ⚙️ Tech Stack Used
| Component | Technology |
|------------|-------------|
| *Smart Contract* | Solidity |
| *Blockchain* | Flow EVM Testnet |
| *Wallet* | MetaMask (configured for Flow EVM Testnet) |
| *Deployment* | Remix IDE |
| *Node Provider* | Flow Testnet RPC endpoint |

---

## 🚀 How to Run Locally
1. *Clone the repository*
   ```bash
   git clone https://github.com/Prnc5804/Hackquest.git
   cd hackquest