# Medical Supply Chain Tracker

## Overview

The Medical Supply Chain Tracker is a blockchain-based solution designed to combat counterfeit pharmaceuticals and ensure drug authenticity throughout the supply chain. This system provides transparent, immutable tracking of medical supplies from manufacturing to patient delivery, with special focus on temperature-sensitive medications that require cold chain monitoring.

## Problem Statement

Counterfeit drugs pose a serious threat to global health, causing approximately 1 million deaths annually according to WHO estimates. Traditional supply chain tracking systems are fragmented, opaque, and vulnerable to manipulation. Our blockchain solution addresses these critical issues by providing:

- **Immutable Records**: All transactions are recorded on the blockchain and cannot be altered
- **Real-time Tracking**: Continuous monitoring of drug location and condition
- **Temperature Monitoring**: Specialized tracking for cold chain requirements
- **Authentication**: Cryptographic verification of drug authenticity
- **Transparency**: All stakeholders can verify drug provenance

## Architecture

### Smart Contracts

#### 1. Drug Authentication Contract (`drug-authentication.clar`)
- **Purpose**: Handles pharmaceutical product registration and authentication
- **Key Features**:
  - Product registration with unique identifiers
  - Batch tracking and verification
  - Manufacturer authentication
  - Transfer of ownership along the supply chain
  - Anti-counterfeiting measures

#### 2. Cold Chain Monitoring Contract (`cold-chain-monitoring.clar`)
- **Purpose**: Monitors temperature-sensitive medication conditions
- **Key Features**:
  - Real-time temperature logging
  - Alert system for temperature violations
  - Compliance tracking with storage requirements
  - Chain of custody for sensitive medications
  - Quality assurance validation

### Core Functionality

1. **Product Registration**: Manufacturers register new pharmaceutical products with unique blockchain identifiers
2. **Batch Tracking**: Each production batch is recorded with detailed metadata
3. **Supply Chain Movement**: Track products as they move through distributors, pharmacies, and healthcare providers
4. **Temperature Monitoring**: Continuous monitoring and logging of temperature conditions for sensitive drugs
5. **Authentication Verification**: Real-time verification of product authenticity at any point in the supply chain
6. **Alert System**: Automated notifications for temperature violations or suspicious activity

## Technology Stack

- **Blockchain Platform**: Stacks (Bitcoin-secured smart contracts)
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet
- **Testing Framework**: Deno + Vitest

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- [Node.js](https://nodejs.org/) (v14 or higher)
- [Git](https://git-scm.com/)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/kivabarnes/Medical-Supply-Chain-Tracker.git
   cd Medical-Supply-Chain-Tracker
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run tests:
   ```bash
   clarinet test
   ```

4. Check contract syntax:
   ```bash
   clarinet check
   ```

### Development

- All smart contracts are located in the `contracts/` directory
- Test files are in the `tests/` directory
- Configuration files are in the `settings/` directory

## Contract Details

### Drug Authentication Contract

**Functions:**
- `register-product`: Register a new pharmaceutical product
- `create-batch`: Create a new production batch
- `transfer-ownership`: Transfer product ownership
- `verify-authenticity`: Verify product authenticity
- `get-product-info`: Retrieve product information

### Cold Chain Monitoring Contract

**Functions:**
- `register-cold-chain-product`: Register temperature-sensitive product
- `log-temperature`: Record temperature reading
- `check-compliance`: Verify temperature compliance
- `get-temperature-history`: Retrieve temperature log
- `alert-temperature-violation`: Trigger temperature violation alert

## Use Cases

1. **Pharmaceutical Manufacturers**: Register products and track production batches
2. **Distributors**: Verify product authenticity and monitor cold chain compliance
3. **Pharmacies**: Authenticate drugs before dispensing to patients
4. **Healthcare Providers**: Ensure medication integrity and patient safety
5. **Regulatory Bodies**: Monitor supply chain compliance and investigate counterfeiting
6. **Patients**: Verify medication authenticity through QR codes or mobile apps

## Benefits

- **Patient Safety**: Reduces risk of counterfeit drugs reaching patients
- **Regulatory Compliance**: Automated compliance with pharmaceutical regulations
- **Cost Reduction**: Minimizes losses from counterfeit products and recalls
- **Supply Chain Efficiency**: Streamlined tracking and verification processes
- **Trust Building**: Increased confidence in pharmaceutical supply chains
- **Data Integrity**: Immutable records prevent data manipulation

## Security Considerations

- All sensitive operations require proper authentication
- Smart contracts are designed with fail-safe mechanisms
- Temperature data is cryptographically secured
- Access controls prevent unauthorized modifications
- Regular security audits and testing

## Future Enhancements

- Integration with IoT sensors for automated data collection
- Mobile application for patient verification
- AI-powered analytics for supply chain optimization
- Cross-border regulatory compliance features
- Integration with existing ERP systems

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

- Project Repository: https://github.com/kivabarnes/Medical-Supply-Chain-Tracker
- Issues: https://github.com/kivabarnes/Medical-Supply-Chain-Tracker/issues

## Acknowledgments

- Stacks Foundation for blockchain infrastructure
- WHO for pharmaceutical safety guidelines
- Healthcare industry partners for requirements validation

---

*This project aims to save lives by ensuring medication authenticity and supply chain integrity through blockchain technology.*