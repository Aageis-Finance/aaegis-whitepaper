## **AAEGIS PROTOCOL - WHITE PAPER**

### **1. EXECUTIVE SUMMARY**

Aaegis Finance is a decentralized, over-collateralized stablecoin protocol built on Solana that enables users to mint stablecoins against SOL collateral while maintaining protocol solvency through automated liquidation mechanisms. The protocol operates as a trustless lending system where users can access liquidity without selling their SOL assets, implementing advanced risk management, automated liquidation, and comprehensive governance systems.

### **2. PROTOCOL OVERVIEW & PHILOSOPHY**

#### **2.1 Vision & Mission**

- **Vision**: Democratize access to stable liquidity while preserving crypto asset ownership
- **Mission**: Create the most secure, efficient, and user-friendly collateralized stablecoin protocol
- **Core Values**: Transparency, Security, Efficiency, Decentralization, Innovation

#### **2.2 Protocol Type & Classification**

- **Primary Type**: Collateralized Stablecoin Protocol
- **Subtype**: Over-collateralized lending system
- **Model**: MakerDAO/DAI style with enhanced features
- **Risk Profile**: Conservative (high collateralization requirements)

#### **2.3 Blockchain Infrastructure**

- **Primary Chain**: Solana Mainnet
- **Test Networks**: Devnet, Testnet
- **Local Development**: Solana CLI, Anchor Framework
- **Consensus**: Proof of Stake (Solana)
- **Block Time**: ~400 milliseconds average

### **3. CORE MECHANICS & MATHEMATICS**

#### **3.1 Vault Creation & Management**

##### **3.1.1 Vault Architecture**

```
Vault Structure:
├── Vault ID (Unique identifier)
├── Owner Address (User wallet)
├── Collateral Type (SOL only)
├── Collateral Amount (in lamports)
├── Debt Amount (in AAEGIS)
├── Created Timestamp
├── Last Activity Timestamp
├── Status (Active, Liquidated, Closed)
├── Risk Score (Dynamic calculation)
└── Liquidation History
```

##### **3.1.2 Vault Creation Process**

1. **User Authentication**: Wallet connection and signature verification
2. **Collateral Validation**: SOL balance and transfer confirmation
3. **Vault Initialization**: Smart contract deployment and configuration
4. **Collateral Locking**: SOL transfer to vault contract
5. **Vault Activation**: Status change to "Active"

##### **3.1.3 Vault Management Functions**

- **Deposit**: Add additional collateral
- **Withdraw**: Remove excess collateral (maintaining minimum ratio)
- **Borrow**: Mint additional stablecoins
- **Repay**: Reduce outstanding debt
- **Close**: Fully repay and close vault

#### **3.2 Stablecoin Minting Process**

##### **3.2.1 Minting Formula**

```
Maximum Borrowable Amount = (Collateral Value × 0.66) - Outstanding Debt
Available Borrowing Power = Max Borrowable - Current Debt
Mintable Amount = min(Available Borrowing Power, User Request)
```

##### **3.2.2 Minting Examples**

```
Example 1: Initial Mint
- User deposits: 1 SOL ($1500)
- Maximum borrowable: $1500 × 0.66 = $990
- User mints: $900 stablecoin
- Collateral ratio: ($1500 / $900) × 100 = 166.67%

Example 2: Additional Mint
- Current collateral: 1 SOL ($1500)
- Current debt: $900
- Available borrowing: ($1500 × 0.66) - $900 = $90
- User can mint additional: $90 stablecoin
```

##### **3.2.3 Minting Constraints**

- **Minimum Collateral Ratio**: 150%
- **Maximum Debt Ceiling**: $1,000,000 per vault
- **Protocol Debt Ceiling**: $100,000,000 total
- **Mint Fee**: 0.5% of minted amount
- **Transaction Cost**: User pays Solana transaction fees

#### **3.3 Collateral Ratio Calculation & Monitoring**

##### **3.3.1 Real-time Ratio Calculation**

```
Collateral Ratio = (Collateral Value / Outstanding Debt) × 100

Where:
- Collateral Value = SOL Amount × Current SOL Price
- Outstanding Debt = Principal + Accrued Interest + Fees
- SOL Price = Oracle feed (Pyth/Chainlink)
```

##### **3.3.2 Risk Zones & Thresholds**

```
Safe Zone (Green): CR > 150%
- Status: Healthy
- Actions: Can borrow more, withdraw excess collateral
- Monitoring: Standard (every block)

Warning Zone (Yellow): 130% < CR ≤ 150%
- Status: At Risk
- Actions: Can repay debt, add collateral
- Monitoring: Enhanced (every 10 blocks)
- Alerts: User notifications, dashboard warnings

Danger Zone (Red): CR ≤ 130%
- Status: Liquidatable
- Actions: Automatic liquidation trigger
- Monitoring: Critical (every block)
- Alerts: Immediate liquidation, user notifications
```

##### **3.3.3 Dynamic Thresholds**

- **Base Threshold**: 130%
- **Market Volatility Adjustment**: ±5% based on SOL volatility
- **Protocol Risk Adjustment**: ±3% based on overall protocol health
- **Governance Adjustment**: ±2% through DAO voting

#### **3.4 Interest Accrual System**

##### **3.4.1 Stability Fee Structure**

```
Annual Interest Rate: 3% APR
Daily Interest Rate: 3% ÷ 365 = 0.00822% per day
Compound Frequency: Daily
Interest Calculation: Compound interest on outstanding debt
```

##### **3.4.2 Interest Calculation Examples**

```
Example 1: 30-day loan
- Principal: $1000
- Daily Rate: 0.00822%
- Interest after 30 days: $1000 × (1 + 0.0000822)^30 - $1000 = $2.47

Example 2: 1-year loan
- Principal: $1000
- Daily Rate: 0.00822%
- Interest after 365 days: $1000 × (1 + 0.0000822)^365 - $1000 = $30.45
```

##### **3.4.3 Interest Collection Methods**

1. **Upon Repayment**: Full interest + principal
2. **Partial Repayment**: Proportional interest calculation
3. **Liquidation**: Interest included in liquidation amount
4. **Vault Closure**: Final interest settlement

### **4. FEE STRUCTURE & ECONOMICS**

#### **4.1 Transaction Fees**

##### **4.1.1 Mint Fee (0.5%)**

```
Calculation: Mint Fee = Minted Amount × 0.005
Example: Mint $1000 → Fee = $1000 × 0.005 = $5
User receives: $995 stablecoin
Protocol collects: $5 fee
```

##### **4.1.2 Redeem Fee (0.5%)**

```
Calculation: Redeem Fee = Burned Amount × 0.005
Example: Burn $1000 → Fee = $1000 × 0.005 = $5
User pays: $1005 stablecoin
Protocol collects: $5 fee
```

##### **4.1.3 Fee Distribution**

- **Protocol Treasury**: 60% (sustainability fund)
- **Stakers**: 30% (governance token holders)
- **Development**: 10% (future development)

#### **4.2 Stability Fees (3% APR)**

##### **4.2.1 Fee Accrual Schedule**

```
Daily: 0.00822%
Weekly: 0.0575%
Monthly: 0.246%
Quarterly: 0.739%
Annually: 3.000%
```

##### **4.2.2 Fee Payment Scenarios**

```
Scenario 1: Immediate Repayment
- Borrow: $1000
- Repay: Same day
- Interest: $0.00822
- Total: $1000.00822

Scenario 2: Monthly Repayment
- Borrow: $1000
- Repay: After 30 days
- Interest: $2.47
- Total: $1002.47

Scenario 3: Annual Repayment
- Borrow: $1000
- Repay: After 365 days
- Interest: $30.45
- Total: $1030.45
```

#### **4.3 Liquidation Penalties (10%)**

##### **4.3.1 Penalty Calculation**

```
Total Penalty = Collateral Value at Liquidation × 0.10
Liquidator Reward = Total Penalty × 0.70
Protocol Treasury = Total Penalty × 0.30
```

##### **4.3.2 Liquidation Examples**

```
Example 1: Standard Liquidation
- Collateral: 1 SOL ($1200)
- Debt: $1000
- Total Penalty: $1200 × 0.10 = $120
- Liquidator Reward: $120 × 0.70 = $84
- Protocol Treasury: $120 × 0.30 = $36
- User Receives: $1200 - $1000 - $120 = $80

Example 2: High-Value Liquidation
- Collateral: 10 SOL ($12000)
- Debt: $8000
- Total Penalty: $12000 × 0.10 = $1200
- Liquidator Reward: $1200 × 0.70 = $840
- Protocol Treasury: $1200 × 0.30 = $360
- User Receives: $12000 - $8000 - $1200 = $2800
```

### **5. LIQUIDATION MECHANISM**

#### **5.1 Liquidation Triggers & Conditions**

##### **5.1.1 Primary Triggers**

1. **Collateral Ratio Threshold**: CR ≤ 130%
2. **Oracle Price Deviation**: >5% from market average
3. **Emergency Governance**: Protocol pause or emergency
4. **Technical Issues**: Smart contract vulnerabilities

##### **5.1.2 Secondary Triggers**

1. **Market Volatility**: SOL price swings >20% in 1 hour
2. **Protocol Health**: Overall system risk >80%
3. **Liquidity Crisis**: Insufficient liquidator participation
4. **Regulatory Issues**: Legal compliance requirements

#### **5.2 Liquidation Process Flow**

##### **5.2.1 Pre-Liquidation Phase**

```
Step 1: Risk Detection
- Smart contract monitors vault health
- Oracle price feeds update
- Risk calculation engine processes data

Step 2: Alert Generation
- User notification (email, push, in-app)
- Dashboard warning indicators
- Liquidator network alerts

Step 3: Grace Period
- 15-minute window for user action
- Opportunity to add collateral or repay debt
- Emergency pause if needed
```

##### **5.2.2 Liquidation Execution**

```
Step 4: Auction Initiation
- Vault marked as liquidatable
- Auction parameters set
- Liquidator bidding opens

Step 5: Bidding Process
- Liquidators submit bids with stablecoins
- Bids include transaction fees and execution speed
- Highest bidder wins (first-come-first-serve)

Step 6: Execution
- Winning liquidator repays debt
- Collateral transferred to liquidator
- Penalty distributed
- Vault status updated
```

##### **5.2.3 Post-Liquidation Phase**

```
Step 7: Settlement
- Transaction confirmation
- State updates
- Event emission

Step 8: Notification
- User informed of liquidation
- Remaining collateral calculation
- Recovery options provided

Step 9: Cleanup
- Vault status reset
- Records archived
- Analytics updated
```

#### **5.3 Liquidator Incentives & Economics**

##### **5.3.1 Profit Calculation**

```
Liquidator Profit = Collateral Value - Debt Repaid + Penalty Reward

Example:
- Collateral: 1 SOL ($1200)
- Debt: $1000
- Penalty: $120
- Liquidator Reward: $84
- Total Profit: $1200 - $1000 + $84 = $284
```

##### **5.3.2 Liquidator Competition**

- **Speed**: First liquidator wins
- **Fee Optimization**: Efficient transaction execution
- **Monitoring**: 24/7 bot networks
- **Risk Assessment**: Vault health evaluation

### **6. SECURITY FEATURES**

#### **6.1 Smart Contract Security**

##### **6.1.1 Code Quality**

- **OpenZeppelin**: Battle-tested contract libraries
- **Rust Version**: Latest stable (Anchor framework)
- **Solana Program**: Built with Anchor framework
- **Code Coverage**: >95% test coverage
- **Static Analysis**: Anchor security audits, Solana program analyzers

##### **6.1.2 Access Control**

- **Multi-signature**: 3-of-5 governance keys
- **Role-based**: Admin, Operator, Emergency roles
- **Timelock**: 24-hour delay for major changes
- **Pausability**: Emergency stop functionality

##### **6.1.3 Upgrade Mechanisms**

- **Proxy Pattern**: Upgradeable contracts
- **Storage Layout**: Immutable storage structure
- **Backward Compatibility**: Maintains user positions
- **Rollback Capability**: Emergency downgrade

#### **6.2 Oracle Security**

##### **6.2.1 Price Feed Sources**

```
Primary: Pyth Network
- SOL/USD: Real-time price feed
- Update Frequency: Every 400ms (Solana block)
- Deviation Threshold: 0.5%
- Heartbeat: Continuous

Secondary: Chainlink
- SOL/USD: Price feed
- Update Frequency: Every 10 seconds
- Deviation Threshold: 1.0%
- Heartbeat: 1 minute

Tertiary: Custom Aggregator
- Multiple DEX price feeds
- Volume-weighted average
- Outlier detection
- Manual override capability
```

##### **6.2.2 Oracle Security Measures**

1. **Multi-source Validation**: 3 independent price feeds
2. **Deviation Detection**: >5% price change triggers alerts
3. **Circuit Breaker**: Automatic pause on extreme volatility
4. **Manual Override**: Governance emergency control
5. **Historical Validation**: Price movement sanity checks

#### **6.3 Risk Management Systems**

##### **6.3.1 Protocol-level Risk Controls**

```
Maximum Vault Size: $1,000,000 per vault
Total Protocol Debt: $100,000,000 ceiling
Collateral Concentration: Max 20% in single vault
Liquidation Efficiency: Target >95% success rate
Recovery Time: Target <1 hour from trigger
```

##### **6.3.2 Dynamic Risk Adjustment**

- **Market Volatility**: Adjusts thresholds based on SOL volatility
- **Protocol Health**: Risk parameters based on system metrics
- **Liquidity Conditions**: Adjusts based on market depth
- **Governance Input**: Community-driven risk management

### **7. GOVERNANCE & UPGRADES**

#### **7.1 Governance Structure**

##### **7.1.1 DAO Organization**

```
Governance Token: AAEGIS
Total Supply: 100,000,000 AAEGIS
Voting Power: 1 AAEGIS = 1 vote
Minimum Quorum: 5% of total supply
Proposal Threshold: 1,000,000 AAEGIS
Execution Delay: 24 hours (timelock)
```

##### **7.1.2 Governance Roles**

- **Token Holders**: Primary decision makers
- **Core Team**: Technical implementation
- **Guardians**: Emergency response team
- **Community**: Proposal submission and discussion

##### **7.1.3 Voting Mechanisms**

```
Standard Proposals:
- Voting Period: 7 days
- Quorum: 5% of total supply
- Approval: >50% of votes cast
- Execution: 24 hours after approval

Emergency Proposals:
- Voting Period: 24 hours
- Quorum: 10% of total supply
- Approval: >75% of votes cast
- Execution: Immediate
```

#### **7.2 Upgrade Mechanisms**

##### **7.2.1 Contract Upgrade Process**

```
Phase 1: Proposal
- Technical specification
- Security audit results
- Community discussion
- Governance proposal

Phase 2: Voting
- 7-day voting period
- Quorum requirement
- Approval threshold
- Timelock activation

Phase 3: Implementation
- Contract deployment
- State migration
- Testing and validation
- Activation
```

##### **7.2.2 Emergency Procedures**

- **Emergency Pause**: Immediate protocol halt
- **Emergency Upgrade**: Fast-track critical fixes
- **Rollback**: Revert to previous version
- **Recovery**: Emergency fund activation

---
