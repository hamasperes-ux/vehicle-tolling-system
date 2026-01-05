
A blockchain-based vehicle tolling system built on Stacks using Clarity smart contracts. This system enables drivers to pay tolls dynamically through verifiable toll NFTs, providing transparent, automated, and secure toll payment processing.

## Overview

The Vehicle Tolling System provides a decentralized infrastructure for managing highway and road tolls. Drivers receive unique toll NFTs representing their toll passage rights, with dynamic pricing based on vehicle type, time of day, and route traveled.

## Core Features

- **NFT-Based Toll Passes**: Each toll transaction is represented as a unique NFT
- **Dynamic Pricing**: Toll rates adjust based on vehicle class, time, and distance
- **Automated Payment Processing**: Smart contract handles all payment verification
- **Vehicle Registration**: Drivers register vehicles with metadata on-chain
- **Toll Gate Management**: Administrative controls for toll gate operations
- **Payment History**: Complete on-chain record of all toll transactions
- **Balance Management**: Prepaid toll balance system for seamless travel
- **Refund Mechanism**: Process refunds for overpayments or disputes

## How It Works

1. **Vehicle Registration**: Drivers register their vehicles with license plate and classification
2. **Balance Loading**: Users deposit STX tokens into their toll account
3. **Toll Payment**: When passing a toll gate, the system processes payment and mints a toll NFT
4. **Verification**: Toll gates can verify NFT ownership to confirm valid passage
5. **History Tracking**: All transactions are permanently recorded on the blockchain

## Technical Details

- Built with Clarity smart contract language
- Deployed on Stacks blockchain
- Uses SIP-009 compliant NFT standard
- Dynamic pricing algorithm based on multiple factors
- Administrative functions for toll gate operators

## Getting Started

### Prerequisites

- Clarinet CLI installed
- Node.js and npm

### Installation

```bash
npm install
```

### Testing

```bash
clarinet check
```

### Development

The main contract is located in `contracts/vehicle-tolling.clar`

## Contract Functions

### Public Functions

- `register-vehicle`: Register a new vehicle
- `load-balance`: Add funds to toll account
- `process-toll`: Process a toll payment and mint NFT
- `transfer-toll-nft`: Transfer toll NFT to another user
- `request-refund`: Request refund for a toll transaction

### Read-Only Functions

- `get-vehicle-info`: Retrieve vehicle registration details
- `get-user-balance`: Check current toll balance
- `get-toll-nft-owner`: Get owner of specific toll NFT
- `get-toll-transaction`: Retrieve toll transaction details
- `get-toll-rate`: Calculate toll rate for given parameters

## Security

- Owner-only administrative functions
- Balance verification before processing
- NFT ownership validation
- Immutable transaction records

## License

MIT
