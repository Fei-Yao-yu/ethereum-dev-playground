# Ethereum Development Playground

## Project: Private Ethereum Testnet on AWS

### Objective
Set up a private Ethereum testnet on AWS EC2 to understand blockchain infrastructure, mining, and smart contract deployment from the ground up.

### Steps Performed
1. **AWS EC2 Setup**: Launched an Ubuntu instance, configured security groups.
2. **Geth Installation**: Installed Go and Geth; set up environment paths.
3. **Genesis Configuration**: Created a custom `genesis.json` file with:
   - Configurable difficulty (for local mining)
   - Pre-funded accounts
   - Gas limit settings
4. **Network Initialization**: Initialized the blockchain database using `geth init`.
5. **Account Creation**: Created primary account(s) using `geth account new`.
6. **Mining**: Started mining on the private network; observed block generation.
7. **Smart Contract Deployment**:
   - Installed Solidity compiler (`solc`)
   - Wrote a simple storage contract in Solidity
   - Deployed using Web3.js on Node.js console
   - Interacted with the contract (read/write) via RPC

### Sample Genesis File
```json
{
  "config": {
    "chainId": 12345,
    "homesteadBlock": 0,
    "eip150Block": 0,
    "eip155Block": 0,
    "eip158Block": 0
  },
  "difficulty": "0x400",
  "gasLimit": "0x8000000",
  "alloc": {
    "0xYourAccountAddress": { "balance": "0x13370000000000000000" }
  }
}
```

### Commands Used
```bash
# Initialize
geth init --datadir ./data genesis.json

# Start node and enable mining
geth --datadir ./data --networkid 12345 --http --http.addr "0.0.0.0" --http.port 8545 --mine --miner.threads 1
```

### Key Learnings
- How blockchain networks are initialized
- The role of genesis file in defining network parameters
- Mining as a local process (PoW simulation)
- Gas mechanics and transaction costs
- Interaction between Geth, Web3.js, and smart contracts

## Future Exploration
- Deploy to public testnets (Goerli/Sepolia)
- Experiment with ERC-20 tokens
- Try Foundry/Hardhat for advanced development