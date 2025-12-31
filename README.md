# DEX AMM Project

## Overview
A simplified Decentralized Exchange (DEX) based on the Automated Market Maker (AMM) model. This protocol allows users to swap between two ERC-20 tokens and provide liquidity to earn trading fees.

## Features
- **Initial Liquidity**: First provider sets the initial price using `sqrt(a * b)`.
- **Proportional Liquidity**: Subsequent providers must match the existing reserve ratio to avoid price manipulation.
- **Swaps**: Constant product formula ($x \times y = k$) with a **0.3% trading fee**.
- **Liquidity Removal**: Providers can burn LP tokens to withdraw their proportional share of reserves and accumulated fees.

## Architecture
- **DEX.sol**: Core logic for pool management, pricing, and swaps.
- **MockERC20.sol**: Standard ERC-20 implementation for testing purposes.

## Mathematical Implementation

### Constant Product Formula
The pool maintains the invariant $x \times y = k$. When a trader adds $\Delta x$ to the pool, the amount of $\Delta y$ they receive is calculated such that $(x + \Delta x) \times (y - \Delta y) = k$.

### Fee Calculation
A 0.3% fee is deducted from the input amount before the swap. This fee remains in the pool, causing $k$ to increase over time and benefiting liquidity providers.
- **Amount Out Formula**: `((amountIn * 997) * reserveOut) / ((reserveIn * 1000) + (amountIn * 997))`

### LP Token Minting
- **Initial Liquidity**: $liquidityMinted = \sqrt{amountA \times amountB}$
- **Subsequent Liquidity**: $liquidityMinted = (amountA \times totalLiquidity) / reserveA$

## Setup Instructions

### Prerequisites
- Docker and Docker Compose installed.
- Node.js 18+ and npm (for local development).

### Installation
1. **Clone the repository**:
   ```bash
   git clone <your-repo-url>
   cd dex-amm

2. **Start Docker environment**:
    docker-compose up -d

3. **Compile contracts**:
    docker-compose exec app npm run compile

4. **Run Tests**:
    docker-compose exec app npm test

5. **Check coverage**:
    docker-compose exec app npm run coverage

