# Architecture Roadmap: Gasless Payments & X402 Protocol

## Milestone 1: Gasless Transaction System (2 Months)

**Goal**: Enable users to interact with applications on Asset Hub without holding PAS/DOT for gas fees.

### Core Components

1.  **Simplified Forwarder Contract**
    -   **What**: A smart contract that executes transactions on behalf of users.
    -   **How**: Verifies EIP-712 signatures and forwards calls to recipient contracts.
    -   **Why**: Enables meta-transactions, the foundation of gasless payments.

2.  **Unified Relay Service (Gasless Module)**
    -   **What**: An off-chain service that submits transactions to the forwarder.
    -   **How**: Receives signed meta-transactions, pays gas fees, and manages nonces.
    -   **Why**: The engine that powers gasless transactions.

3.  **Recipient Contract Pattern**
    -   **What**: A pattern for contracts to extract the real sender from forwarded calls.
    -   **How**: Inherits from a base contract with `_msgSender()` function.
    -   **Why**: Ensures contracts can identify the true user.

### Deliverables

-   Production-ready forwarder contract for Asset Hub.
-   Unified relay service with gasless module.
-   Developer documentation for recipient contracts.
-   Demo application showcasing gasless transfers.

## Milestone 2: X402 Payment Protocol (2 Months)

**Goal**: Implement HTTP-native payments for protected resources using USDT.

### Core Components

1.  **USDT Wrapper Contract**
    -   **What**: A smart contract that wraps native USDT on Asset Hub.
    -   **How**: Uses precompiles to interact with native USDT inside solidity contracts, adds EIP-3009 functionality.
    -   **Why**: Enables gasless USDT transfers for X402 payments.

2.  **Unified Relay Service (X402 Module)**
    -   **What**: A module within the unified service that handles X402 payments.
    -   **How**: Issues 402 challenges, verifies payment proofs, and grants access.
    -   **Why**: The core of the X402 payment flow.

3.  **Frontend Integration**
    -   **What**: A frontend template for handling X402 challenges and payments on Asset Hub.
    -   **How**: Intercepts 402 responses, prompts user for payment, and submits proof.
    -   **Why**: Provides a seamless user experience for X402 payments.

### Deliverables

-   Production-ready USDT wrapper contract with EIP-3009 support.
-   X402 module for the unified relay service.
-   Frontend template using x402 payments.

## Milestone 3: Ecosystem Tool Integrations (1 Month)

**Goal**: Drive adoption by integrating with popular Polkadot frontend tools.

### Core Components

1.  **DotConnect Integration**
    -   **What**: A template demonstrating gasless payments with DotConnect.
    -   **How**: Use DotConnect for wallet connection and transaction signing.
    -   **Why**: Reach developers using DotConnect.

2.  **ReactiveDot Integration**
    -   **What**: A template showcasing reactive state management with gasless payments.
    -   **How**: Use ReactiveDot for real-time updates and state synchronization.
    -   **Why**: Target developers building reactive applications.

3.  **Polkadot UI Integration**
    -   **What**: A template using Polkadot UI components for a consistent look and feel.
    -   **How**: Build a dApp with Polkadot UI and gasless/X402 payments.
    -   **Why**: Promote best practices for UI/UX in the Polkadot ecosystem.

4.  **Dedot Integration**
    -   **What**: A template demonstrating type-safe API interactions with Dedot.
    -   **How**: Use Dedot for compile-time checking and API safety.
    -   **Why**: Attract developers who prioritize type safety and robustness.

### Deliverables

-   Four complete templates demonstrating real-world payment use cases.
-   Comprehensive documentation for each template.
-   Joint announcements with partner teams.
