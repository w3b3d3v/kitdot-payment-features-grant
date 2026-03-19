X402 Payment Protocol
=====================

Architecture & Implementation Roadmap for Passet Hub

Including USDT Integration Research | Prepared by Manus AI | November
2025

Table of Contents
-----------------

-   [Executive Summary](#executive-summary)
-   [What is X402?](#what-is-x402)
-   [Protocol Architecture](#protocol-architecture)
-   [USDT Integration Research](#usdt-research)
-   [EIP-3009 Implementation](#eip3009-implementation)
-   [Facilitator Development](#facilitator-development)
-   [Passet Hub Integration](#passet-hub-integration)
-   [Implementation Roadmap](#implementation-roadmap)
-   [Testing Strategy](#testing-strategy)

Executive Summary
-----------------

**Goal:** Implement HTTP-native payments on Passet Hub using the X402
protocol, enabling seamless programmatic payments for AI agents, APIs,
and web services using USDT and DOT tokens.

The X402 protocol represents a revolutionary approach to internet
payments by leveraging the HTTP 402 "Payment Required" status code to
enable instant, programmatic payments without registration, OAuth, or
complex authentication flows. Developed by Coinbase and supported by
major infrastructure providers including Cloudflare, X402 provides a
blockchain-agnostic payment standard that works seamlessly with existing
HTTP infrastructure.

This report presents a comprehensive architecture and implementation
roadmap for deploying X402 payments on Passet Hub, Polkadot's
EVM-compatible smart contract platform. The implementation faces unique
challenges due to Passet Hub's PolkaVM architecture and the lack of
native EIP-3009 support in standard USDT. Through extensive research and
analysis, we have identified viable paths forward including deploying
custom EIP-3009 compatible tokens and building a self-hosted facilitator
adapted for PolkaVM's constraints.

#### Critical Finding: Standard USDT Incompatible

Standard Tether USDT (0xdac17f958d2ee523a2206206994597c13d831ec7) does
NOT implement EIP-3009 and cannot be used directly with X402. A custom
implementation is required.

<table>
<thead>
<tr class="header">
<th>Component</th>
<th>Status</th>
<th>Timeline</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Custom USDT Token</strong></td>
<td><span class="tag tag-warning">Design Ready</span></td>
<td>Weeks 1-2</td>
</tr>
<tr class="even">
<td><strong>Self-Hosted Facilitator</strong></td>
<td><span class="tag tag-warning">Adaptation Required</span></td>
<td>Weeks 1-2</td>
</tr>
<tr class="odd">
<td><strong>Payment Escrow Contract</strong></td>
<td><span class="tag tag-info">Planned</span></td>
<td>Weeks 3-4</td>
</tr>
<tr class="even">
<td><strong>HTTP 402 Server</strong></td>
<td><span class="tag tag-info">Planned</span></td>
<td>Weeks 3-4</td>
</tr>
<tr class="odd">
<td><strong>Frontend &amp; UX</strong></td>
<td><span class="tag tag-info">Planned</span></td>
<td>Weeks 5-6</td>
</tr>
</tbody>
</table>

What is X402?
-------------

### Overview

X402 is an open standard for internet-native payments built around the
HTTP 402 "Payment Required" status code. The protocol enables users and
autonomous agents to pay for resources via API without requiring
registration, email addresses, OAuth flows, or complex cryptographic
operations. By leveraging standard HTTP headers and blockchain
settlement, X402 provides a seamless payment experience that feels
natural to both Web2 and Web3 developers.

### Core Principles

<table>
<thead>
<tr class="header">
<th>Principle</th>
<th>Description</th>
<th>Benefit</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Zero Fees</strong></td>
<td>Protocol charges 0% fees for merchants and customers</td>
<td>Maximum value retention, no rent extraction</td>
</tr>
<tr class="even">
<td><strong>Instant Settlement</strong></td>
<td>Payments settle in ~6 seconds at blockchain speed</td>
<td>Real-time commerce without T+2 delays</td>
</tr>
<tr class="odd">
<td><strong>Blockchain Agnostic</strong></td>
<td>Not tied to any specific blockchain or token</td>
<td>Flexibility and future-proofing</td>
</tr>
<tr class="even">
<td><strong>Frictionless</strong></td>
<td>As little as 1 line of middleware code</td>
<td>Rapid integration and deployment</td>
</tr>
<tr class="odd">
<td><strong>Web Native</strong></td>
<td>Works with existing HTTP stacks via headers</td>
<td>No infrastructure overhaul required</td>
</tr>
</tbody>
</table>

### Use Cases

#### AI Agent Payments

Enable AI agents to autonomously pay for API calls, data access, and
computational resources. Agents can operate without human intervention,
making micro-payments for each request.

#### Content Monetization

Allow content creators to charge per-article, per-video, or per-download
without subscriptions. Users pay only for what they consume, with
instant settlement to creators.

#### API Metering

Implement pay-per-use pricing for APIs without complex billing systems.
Each API call includes a micro-payment, eliminating the need for monthly
subscriptions or credit card processing.

#### IoT Device Payments

Enable IoT devices to pay for services automatically. Smart devices can
purchase data, storage, or computational resources as needed without
human intervention.

### Payment Flow

#### 11-Step X402 Payment Process

1.  **Initial Request:** Client makes HTTP request to protected resource
2.  **Payment Challenge:** Server responds with HTTP 402 status and
    payment details in X-PAYMENT-REQUIRED header
3.  **Payment Creation:** Client creates payment payload using wallet
    and EIP-3009 signature
4.  **Payment Submission:** Client resubmits request with X-PAYMENT
    header containing signed authorization
5.  **Server Verification:** Server verifies payment locally or via
    facilitator
6.  **Facilitator Validation:** Facilitator validates payment against
    scheme requirements (amount, token, expiration)
7.  **Request Processing:** Server processes request if payment is valid
8.  **Settlement Initiation:** Server initiates blockchain settlement
    via facilitator
9.  **On-Chain Submission:** Facilitator submits
    transferWithAuthorization transaction to blockchain
10. **Settlement Confirmation:** Blockchain confirms transaction, tokens
    transferred
11. **Resource Delivery:** Server delivers resource with
    X-PAYMENT-RESPONSE header containing settlement details

### Key Components

<table>
<thead>
<tr class="header">
<th>Component</th>
<th>Role</th>
<th>Responsibilities</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Client</strong></td>
<td>Payment initiator</td>
<td>Create payment signatures, submit requests</td>
</tr>
<tr class="even">
<td><strong>Server</strong></td>
<td>Resource provider</td>
<td>Challenge for payment, verify signatures, deliver resources</td>
</tr>
<tr class="odd">
<td><strong>Facilitator</strong></td>
<td>Payment processor</td>
<td>Validate payments, submit to blockchain, confirm settlement</td>
</tr>
<tr class="even">
<td><strong>Blockchain</strong></td>
<td>Settlement layer</td>
<td>Execute token transfers, provide finality</td>
</tr>
<tr class="odd">
<td><strong>Token Contract</strong></td>
<td>Payment medium</td>
<td>Handle EIP-3009 transferWithAuthorization</td>
</tr>
</tbody>
</table>

Protocol Architecture
---------------------

### Facilitator Models

The X402 protocol supports three facilitator deployment models, each
with different trade-offs in terms of control, complexity, and network
support. The facilitator is responsible for payment verification and
blockchain settlement, acting as a bridge between the HTTP layer and the
blockchain layer.

<table>
<thead>
<tr class="header">
<th>Model</th>
<th>Networks Supported</th>
<th>Production Ready</th>
<th>Requirements</th>
<th>Passet Hub Compatible</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>CDP-Hosted</strong></td>
<td>Base, Base Sepolia, Solana, Solana Devnet</td>
<td><span class="tag tag-success">Yes</span></td>
<td>CDP API keys</td>
<td><span class="tag tag-error">No</span></td>
</tr>
<tr class="even">
<td><strong>Community-Maintained</strong></td>
<td>Base Sepolia, Solana Devnet (testnet only)</td>
<td><span class="tag tag-warning">No</span></td>
<td>None</td>
<td><span class="tag tag-error">No</span></td>
</tr>
<tr class="odd">
<td><strong>Self-Hosted</strong></td>
<td>Any EVM or Solana network</td>
<td><span class="tag tag-success">Yes</span></td>
<td>RPC endpoint, gas wallet</td>
<td><span class="tag tag-success">Yes</span></td>
</tr>
</tbody>
</table>

#### Passet Hub Requirement: Self-Hosted Facilitator

Since Passet Hub is not currently supported by CDP-hosted or
community-maintained facilitators, the **self-hosted facilitator model**
is the only viable option. This provides full control and the ability to
implement PolkaVM-specific adaptations.

### EIP-3009 Token Requirements

All X402 facilitators require EIP-3009 compatible tokens on their
supported networks. EIP-3009 is a standard that enables gasless token
transfers through signature-based authorization, eliminating the need
for separate approval transactions. This is critical for X402's seamless
payment experience.

#### EIP-3009 Core Functions

    // Transfer tokens with signature authorization
    function transferWithAuthorization(
        address from,
        address to,
        uint256 value,
        uint256 validAfter,
        uint256 validBefore,
        bytes32 nonce,
        uint8 v,
        bytes32 r,
        bytes32 s
    ) external;

    // Receive tokens with signature authorization
    function receiveWithAuthorization(
        address from,
        address to,
        uint256 value,
        uint256 validAfter,
        uint256 validBefore,
        bytes32 nonce,
        uint8 v,
        bytes32 r,
        bytes32 s
    ) external;

    // EIP-712 domain separator for signature verification
    function DOMAIN_SEPARATOR() external view returns (bytes32);

    // Token metadata for EIP-712
    function name() external view returns (string memory);
    function version() external view returns (string memory);

### Payment Verification Flow

The facilitator performs several critical verification steps before
submitting transactions to the blockchain. This multi-layered validation
ensures payment integrity and prevents common attack vectors.

<table>
<thead>
<tr class="header">
<th>Verification Step</th>
<th>Purpose</th>
<th>Failure Action</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Signature Validation</strong></td>
<td>Ensure payment authorized by token holder</td>
<td>Reject payment, return error</td>
</tr>
<tr class="even">
<td><strong>Amount Verification</strong></td>
<td>Confirm payment amount matches requirement</td>
<td>Reject payment, return error</td>
</tr>
<tr class="odd">
<td><strong>Token Check</strong></td>
<td>Validate correct token contract used</td>
<td>Reject payment, return error</td>
</tr>
<tr class="even">
<td><strong>Expiration Check</strong></td>
<td>Ensure payment within valid time window</td>
<td>Reject payment, return error</td>
</tr>
<tr class="odd">
<td><strong>Nonce Validation</strong></td>
<td>Prevent replay attacks</td>
<td>Reject payment, return error</td>
</tr>
<tr class="even">
<td><strong>Balance Check</strong></td>
<td>Verify sender has sufficient tokens</td>
<td>Reject payment, return error</td>
</tr>
</tbody>
</table>

USDT Integration Research
-------------------------

### Standard USDT Analysis

Through comprehensive research including source code review and
documentation analysis, we have identified critical limitations with
standard Tether USDT that prevent direct X402 integration.

#### Critical Finding: No EIP-3009 Support

**Standard Tether USDT does NOT implement EIP-3009.** The contract was
deployed in 2017 using Solidity 0.4.17, before EIP-3009 existed. It
lacks all required functions for X402 integration.

#### USDT Contract Details

<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Value</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Contract Address</strong></td>
<td>0xdac17f958d2ee523a2206206994597c13d831ec7</td>
</tr>
<tr class="even">
<td><strong>Solidity Version</strong></td>
<td>0.4.17 (from 2017)</td>
</tr>
<tr class="odd">
<td><strong>EIP-3009 Support</strong></td>
<td><span class="tag tag-error">No</span></td>
</tr>
<tr class="even">
<td><strong>EIP-2612 (Permit)</strong></td>
<td><span class="tag tag-error">No</span></td>
</tr>
<tr class="odd">
<td><strong>transferWithAuthorization</strong></td>
<td><span class="tag tag-error">Not Implemented</span></td>
</tr>
<tr class="even">
<td><strong>DOMAIN_SEPARATOR</strong></td>
<td><span class="tag tag-error">Not Implemented</span></td>
</tr>
</tbody>
</table>

### Alternative USDT Implementations

Research has identified several modern USDT implementations that DO
support EIP-3009, providing potential templates for Passet Hub
deployment.

#### 1. USDT0 (OpenZeppelin Audited)

**Status:** Production-ready, OpenZeppelin audited (January 2025)

**Features:** Full EIP-3009 support, EIP-2612 (permit), modern Solidity,
security-focused

**Use Case:** Deployed on Arbitrum as USDT upgrade

**Advantage:** Audited by industry leader, proven in production

**Challenge:** May require adaptation for PolkaVM constraints

#### 2. txfusion/tether-l2

**Status:** Open source, designed for L2 networks

**Features:** EIP-3009 compatible, EIP-1271 smart account support,
optimized for L2

**Use Case:** Shared bridge infrastructure for L2 deployments

**Advantage:** Designed for L2 constraints, similar to PolkaVM

**Challenge:** May still require PolkaVM-specific modifications

#### 3. Polygon Bridged USDT

**Status:** Production on Polygon

**EIP-3009 Support:** <span class="tag tag-error">No</span>

**Note:** Explicitly documented as NOT compatible with EIP-3009, similar
to Polygon USDC

**Conclusion:** Not suitable as a template

### USDT Integration Options for Passet Hub

#### Option 1: Deploy Custom EIP-3009 USDT (Recommended)

#### Approach

Deploy a custom USDT implementation with full EIP-3009 support,
optimized for PolkaVM constraints.

#### Implementation Strategy

-   Base on USDT0 or txfusion/tether-l2 implementation
-   Simplify for PolkaVM (no constructor storage operations)
-   Use immutable variables and inline logic
-   Implement all EIP-3009 required functions
-   Add PolkaVM-specific optimizations
-   Thorough testing on Passet Hub

#### Advantages

-   Full control over implementation
-   Optimized for PolkaVM specifics
-   Can avoid constructor storage issues
-   Complete X402 compatibility

#### Disadvantages

-   Not "official" Tether USDT
-   Requires bridge or liquidity mechanism
-   Trust and adoption challenges
-   Need backing/redemption strategy

#### Option 2: Wrapper Contract Approach

#### Approach

Create a wrapper contract around standard USDT that adds EIP-3009
functionality through a deposit/withdraw mechanism.

#### Implementation Strategy

-   Deploy standard USDT (or bridge from Ethereum)
-   Create wrapper contract with EIP-3009 interface
-   Users deposit USDT, receive wrapped USDT
-   Wrapped version supports transferWithAuthorization
-   Redeem mechanism to unwrap back to standard USDT

#### Advantages

-   Can use "real" USDT if bridged
-   Modular design, easier to update
-   Clear separation of concerns

#### Disadvantages

-   Additional complexity
-   Extra gas costs for wrap/unwrap
-   Two-token system confusing for users
-   Liquidity split between wrapped and unwrapped

#### Option 3: Use DOT with EIP-3009 Wrapper

#### Approach

Since DOT is native to Polkadot, create an ERC-20 wrapped DOT with
EIP-3009 support for X402 payments.

#### Implementation Strategy

-   Create wrapped DOT ERC-20 contract
-   Implement EIP-3009 interface
-   Bridge to native DOT for redemption
-   Use DOT as payment medium instead of stablecoin

#### Advantages

-   Native Polkadot token
-   No external dependencies
-   Full control over implementation
-   Natural fit for Polkadot ecosystem

#### Disadvantages

-   Not a stablecoin - price volatility
-   May not meet use case requirements
-   Users need to handle price risk
-   Less familiar for Web2 developers

### Recommended Approach

#### Deploy Custom EIP-3009 USDT (Option 1)

For X402 integration on Passet Hub, we recommend deploying a custom USDT
implementation based on USDT0 or txfusion/tether-l2, simplified for
PolkaVM constraints. This provides the best balance of compatibility,
control, and user experience.

**Naming Convention:** Use a clear name like "USDT-PH" (USDT Passet Hub)
or "phUSDT" to distinguish from standard USDT while maintaining brand
recognition.

**Backing Strategy:** Establish a clear backing mechanism through
either:

-   Bridge from Ethereum USDT (if technically feasible)
-   Independent backing with transparent reserves
-   Algorithmic stability mechanism
-   Accept as independent stablecoin with market-driven value

EIP-3009 Implementation
-----------------------

### Technical Specification

EIP-3009 defines a standard interface for signature-based token
transfers, enabling gasless transactions and seamless integration with
payment protocols like X402. The implementation requires careful
attention to security, particularly signature verification and replay
protection.

### Core Contract Structure

    // SPDX-License-Identifier: MIT
    pragma solidity ^0.8.28;

    contract USDTPH {
        // Token metadata
        string private constant NAME = "USDT Passet Hub";
        string private constant SYMBOL = "USDT-PH";
        string private constant VERSION = "1";
        uint8 private constant DECIMALS = 6;
        
        // State variables
        mapping(address => uint256) private _balances;
        mapping(address => mapping(address => uint256)) private _allowances;
        mapping(address => mapping(bytes32 => bool)) private _authorizationStates;
        uint256 private _totalSupply;
        
        // EIP-712 type hashes
        bytes32 private constant TRANSFER_WITH_AUTHORIZATION_TYPEHASH = keccak256(
            "TransferWithAuthorization(address from,address to,uint256 value,uint256 validAfter,uint256 validBefore,bytes32 nonce)"
        );
        
        // Events
        event Transfer(address indexed from, address indexed to, uint256 value);
        event Approval(address indexed owner, address indexed spender, uint256 value);
        event AuthorizationUsed(address indexed authorizer, bytes32 indexed nonce);
        
        // EIP-712 domain separator (computed on-demand for PolkaVM)
        function DOMAIN_SEPARATOR() public view returns (bytes32) {
            return keccak256(abi.encode(
                keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
                keccak256(bytes(NAME)),
                keccak256(bytes(VERSION)),
                block.chainid,
                address(this)
            ));
        }
        
        // EIP-3009: Transfer with authorization
        function transferWithAuthorization(
            address from,
            address to,
            uint256 value,
            uint256 validAfter,
            uint256 validBefore,
            bytes32 nonce,
            uint8 v,
            bytes32 r,
            bytes32 s
        ) external {
            require(block.timestamp > validAfter, "Authorization not yet valid");
            require(block.timestamp < validBefore, "Authorization expired");
            require(!_authorizationStates[from][nonce], "Authorization already used");
            
            bytes32 digest = keccak256(abi.encodePacked(
                "\x19\x01",
                DOMAIN_SEPARATOR(),
                keccak256(abi.encode(
                    TRANSFER_WITH_AUTHORIZATION_TYPEHASH,
                    from,
                    to,
                    value,
                    validAfter,
                    validBefore,
                    nonce
                ))
            ));
            
            address signer = ecrecover(digest, v, r, s);
            require(signer == from, "Invalid signature");
            
            _authorizationStates[from][nonce] = true;
            _transfer(from, to, value);
            
            emit AuthorizationUsed(from, nonce);
        }
        
        // Internal transfer logic
        function _transfer(address from, address to, uint256 value) internal {
            require(from != address(0), "Transfer from zero address");
            require(to != address(0), "Transfer to zero address");
            require(_balances[from] >= value, "Insufficient balance");
            
            _balances[from] -= value;
            _balances[to] += value;
            
            emit Transfer(from, to, value);
        }
        
        // Standard ERC-20 functions
        function name() external pure returns (string memory) {
            return NAME;
        }
        
        function symbol() external pure returns (string memory) {
            return SYMBOL;
        }
        
        function decimals() external pure returns (uint8) {
            return DECIMALS;
        }
        
        function version() external pure returns (string memory) {
            return VERSION;
        }
        
        function totalSupply() external view returns (uint256) {
            return _totalSupply;
        }
        
        function balanceOf(address account) external view returns (uint256) {
            return _balances[account];
        }
        
        // ... additional ERC-20 functions
    }

### PolkaVM Adaptations

#### Critical: No Constructor Storage Operations

The contract uses constants and computes the domain separator on-demand
to avoid storage operations in the constructor. This is essential for
PolkaVM compatibility.

<table>
<thead>
<tr class="header">
<th>Adaptation</th>
<th>Standard Pattern</th>
<th>PolkaVM Pattern</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Token Metadata</strong></td>
<td>Storage variables set in constructor</td>
<td>Constants defined at compile time</td>
</tr>
<tr class="even">
<td><strong>Domain Separator</strong></td>
<td>Computed once in constructor, cached</td>
<td>Computed on-demand in view function</td>
</tr>
<tr class="odd">
<td><strong>Type Hashes</strong></td>
<td>May be computed in constructor</td>
<td>Defined as constants</td>
</tr>
<tr class="even">
<td><strong>Inheritance</strong></td>
<td>Multiple OpenZeppelin contracts</td>
<td>Inline implementations, minimal inheritance</td>
</tr>
<tr class="odd">
<td><strong>Libraries</strong></td>
<td>SafeMath, ECDSA, etc.</td>
<td>Inline logic, built-in overflow protection</td>
</tr>
</tbody>
</table>

### Security Considerations

#### Replay Protection

The contract uses a nonce-based replay protection mechanism where each
authorization can only be used once. The nonce is a bytes32 value chosen
by the authorizer, providing flexibility in nonce management strategies.

    mapping(address => mapping(bytes32 => bool)) private _authorizationStates;

    function transferWithAuthorization(..., bytes32 nonce, ...) external {
        require(!_authorizationStates[from][nonce], "Authorization already used");
        // ... signature verification
        _authorizationStates[from][nonce] = true;
        // ... execute transfer
    }

#### Time-Bound Authorization

Authorizations include validAfter and validBefore timestamps, creating a
time window during which the authorization is valid. This prevents stale
authorizations from being executed and provides additional security.

    require(block.timestamp > validAfter, "Authorization not yet valid");
    require(block.timestamp < validBefore, "Authorization expired");

#### Signature Verification

The contract uses EIP-712 typed structured data for signatures,
providing a secure and user-friendly signing experience. The signature
covers all authorization parameters along with the domain separator.

    bytes32 digest = keccak256(abi.encodePacked(
        "\x19\x01",
        DOMAIN_SEPARATOR(),
        keccak256(abi.encode(
            TRANSFER_WITH_AUTHORIZATION_TYPEHASH,
            from, to, value, validAfter, validBefore, nonce
        ))
    ));

    address signer = ecrecover(digest, v, r, s);
    require(signer == from, "Invalid signature");

Facilitator Development
-----------------------

### Self-Hosted Facilitator Architecture

Since Passet Hub is not supported by existing facilitator
infrastructure, we must implement a self-hosted facilitator adapted for
PolkaVM's unique characteristics. The facilitator serves as the bridge
between HTTP payment requests and blockchain settlement.

### Core Components

<table>
<thead>
<tr class="header">
<th>Component</th>
<th>Technology</th>
<th>Responsibilities</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>HTTP Server</strong></td>
<td>Node.js / Express</td>
<td>Handle payment verification requests</td>
</tr>
<tr class="even">
<td><strong>Signature Validator</strong></td>
<td>ethers.js</td>
<td>Verify EIP-712 signatures off-chain</td>
</tr>
<tr class="odd">
<td><strong>Blockchain Client</strong></td>
<td>ethers.js / web3.js</td>
<td>Submit transactions to Passet Hub</td>
</tr>
<tr class="even">
<td><strong>Gas Estimator</strong></td>
<td>Custom logic</td>
<td>Estimate PolkaVM resource costs</td>
</tr>
<tr class="odd">
<td><strong>Transaction Manager</strong></td>
<td>Custom logic</td>
<td>Handle nonce management, retries</td>
</tr>
<tr class="even">
<td><strong>Database</strong></td>
<td>PostgreSQL</td>
<td>Track settlements, prevent replays</td>
</tr>
</tbody>
</table>

### PolkaVM-Specific Adaptations

#### Multi-Dimensional Resource Metering

Unlike Ethereum's single gas metric, PolkaVM uses three separate
resource dimensions. The facilitator must handle this complexity when
estimating costs and submitting transactions.

#### Resource Dimensions

-   **ref\_time:** Computation time (similar to traditional gas)
-   **proof\_size:** State proof size for validator verification
-   **storage\_deposit:** State bloat management through deposits

**Implementation Note:** The Ethereum RPC proxy automatically maps these
three dimensions into a single gas value for compatibility. However, the
facilitator should be aware of this multi-dimensional model for accurate
cost estimation and monitoring.

#### Existential Deposit Handling

Passet Hub requires accounts to maintain a minimum balance (existential
deposit) to remain active. The facilitator must ensure payment amounts
account for this requirement, particularly when creating new recipient
accounts.

    // Pseudo-code for existential deposit handling
    const EXISTENTIAL_DEPOSIT = ethers.utils.parseEther("0.01"); // Example value

    async function validatePayment(payment) {
        const recipientBalance = await provider.getBalance(payment.to);
        
        if (recipientBalance.isZero()) {
            // New account - ensure payment exceeds existential deposit
            if (payment.value.lt(EXISTENTIAL_DEPOSIT)) {
                throw new Error("Payment below existential deposit for new account");
            }
        }
        
        // ... additional validation
    }

### Facilitator API

#### Verify Payment Endpoint

    POST /verify
    Content-Type: application/json

    {
        "from": "0x...",
        "to": "0x...",
        "value": "1000000",
        "validAfter": 1699564800,
        "validBefore": 1699651200,
        "nonce": "0x...",
        "signature": {
            "v": 27,
            "r": "0x...",
            "s": "0x..."
        },
        "token": "0x..."
    }

    Response:
    {
        "valid": true,
        "message": "Payment verified"
    }

#### Submit Payment Endpoint

    POST /submit
    Content-Type: application/json

    {
        "from": "0x...",
        "to": "0x...",
        "value": "1000000",
        "validAfter": 1699564800,
        "validBefore": 1699651200,
        "nonce": "0x...",
        "signature": {
            "v": 27,
            "r": "0x...",
            "s": "0x..."
        },
        "token": "0x..."
    }

    Response:
    {
        "txHash": "0x...",
        "status": "pending"
    }

#### Check Settlement Endpoint

    GET /settlement/:txHash

    Response:
    {
        "txHash": "0x...",
        "status": "confirmed",
        "blockNumber": 12345678,
        "confirmations": 12
    }

Passet Hub Integration
----------------------

### Network Configuration

<table>
<thead>
<tr class="header">
<th>Property</th>
<th>Value</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Network Name</strong></td>
<td>Passet Hub (Paseo TestNet)</td>
</tr>
<tr class="even">
<td><strong>Chain ID</strong></td>
<td>420420422 (0x1911f0a6)</td>
</tr>
<tr class="odd">
<td><strong>RPC Endpoint</strong></td>
<td>https://testnet-passet-hub-eth-rpc.polkadot.io</td>
</tr>
<tr class="even">
<td><strong>Block Explorer</strong></td>
<td>https://blockscout-passet-hub.parity-testnet.parity.io</td>
</tr>
<tr class="odd">
<td><strong>Faucet</strong></td>
<td>https://faucet.polkadot.io/?parachain=1111</td>
</tr>
<tr class="even">
<td><strong>Native Token</strong></td>
<td>PAS</td>
</tr>
</tbody>
</table>

### Hardhat Configuration

    require("@nomicfoundation/hardhat-toolbox");
    require("@parity/hardhat-polkadot");
    const { vars } = require("hardhat/config");

    module.exports = {
        solidity: "0.8.28",
        resolc: {
            version: "0.3.0",
            compilerSource: "npm"
        },
        networks: {
            passetHub: {
                polkavm: true,
                url: "https://testnet-passet-hub-eth-rpc.polkadot.io",
                accounts: [vars.get("PRIVATE_KEY")],
                chainId: 420420422
            }
        }
    };

### Deployment Workflow

#### Step 1: Deploy Custom USDT Token

    npx hardhat compile
    npx hardhat ignition deploy ./ignition/modules/USDTPH.js --network passetHub

Save the deployed token address for facilitator configuration.

#### Step 2: Deploy Payment Escrow Contract

    npx hardhat ignition deploy ./ignition/modules/PaymentEscrow.js --network passetHub

Pass the token address as a constructor parameter.

#### Step 3: Configure Facilitator

    // .env file
    PASSET_HUB_RPC=https://testnet-passet-hub-eth-rpc.polkadot.io
    USDT_TOKEN_ADDRESS=0x...
    ESCROW_CONTRACT_ADDRESS=0x...
    FACILITATOR_PRIVATE_KEY=0x...
    CHAIN_ID=420420422

#### Step 4: Start Facilitator Service

    npm install
    npm run build
    npm start

Verify the service is running and can communicate with Passet Hub.

### Testing on Passet Hub

Obtain PAS tokens from faucet for gas

Deploy USDT-PH token contract

Mint test tokens to test accounts

Test transferWithAuthorization function

Verify signature validation works correctly

Test facilitator payment verification

Test end-to-end X402 payment flow

Monitor gas costs and optimize

Implementation Roadmap
----------------------

The following 6-week roadmap provides a structured approach to
implementing X402 payments on Passet Hub. Each phase builds upon the
previous one, with clear milestones and deliverables.

### Phase 1: Token Deployment & Facilitator Setup (Weeks 1-2)

#### Objectives

-   Deploy custom EIP-3009 compatible USDT on Passet Hub
-   Set up self-hosted facilitator infrastructure
-   Adapt facilitator for PolkaVM specifics
-   Conduct basic end-to-end payment test

#### Tasks

<table>
<thead>
<tr class="header">
<th>Task</th>
<th>Duration</th>
<th>Deliverable</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>USDT Contract Development</td>
<td>3 days</td>
<td>USDT-PH contract with EIP-3009 support</td>
</tr>
<tr class="even">
<td>PolkaVM Optimization</td>
<td>2 days</td>
<td>Contract adapted for constructor constraints</td>
</tr>
<tr class="odd">
<td>Contract Deployment</td>
<td>1 day</td>
<td>Deployed and verified on Passet Hub</td>
</tr>
<tr class="even">
<td>Facilitator Setup</td>
<td>2 days</td>
<td>Forked and configured X402 facilitator</td>
</tr>
<tr class="odd">
<td>PolkaVM Adaptations</td>
<td>2 days</td>
<td>Multi-dimensional gas handling implemented</td>
</tr>
<tr class="even">
<td>Basic Testing</td>
<td>2 days</td>
<td>End-to-end payment flow validated</td>
</tr>
</tbody>
</table>

#### Success Criteria

-   USDT-PH token deploys successfully on Passet Hub
-   transferWithAuthorization function works correctly
-   Facilitator can verify and submit payments
-   Basic X402 payment flow completes end-to-end

### Phase 2: Smart Contract & Server Development (Weeks 3-4)

#### Objectives

-   Develop payment escrow contract
-   Implement proof-of-payment verification
-   Build HTTP 402 challenge/response server
-   Integrate all components

#### Tasks

<table>
<thead>
<tr class="header">
<th>Task</th>
<th>Duration</th>
<th>Deliverable</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Escrow Contract Development</td>
<td>3 days</td>
<td>Time-locked payment escrow with disputes</td>
</tr>
<tr class="even">
<td>Proof-of-Payment Logic</td>
<td>2 days</td>
<td>On-chain cryptographic verification</td>
</tr>
<tr class="odd">
<td>HTTP 402 Server</td>
<td>3 days</td>
<td>Challenge/response server with security</td>
</tr>
<tr class="even">
<td>Facilitator Integration</td>
<td>2 days</td>
<td>Server integrated with facilitator</td>
</tr>
<tr class="odd">
<td>Testing</td>
<td>2 days</td>
<td>Comprehensive integration tests</td>
</tr>
</tbody>
</table>

#### Success Criteria

-   Escrow contract handles time-locked payments
-   Proof-of-payment verification works on-chain
-   HTTP 402 server issues challenges correctly
-   All components integrate smoothly

### Phase 3: Frontend & UX Implementation (Weeks 5-6)

#### Objectives

-   Design Web2-like onboarding flow
-   Develop responsive, accessible UI
-   Implement robust error handling
-   Conduct user testing

#### Tasks

<table>
<thead>
<tr class="header">
<th>Task</th>
<th>Duration</th>
<th>Deliverable</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>UX Design</td>
<td>2 days</td>
<td>Wireframes and user flow diagrams</td>
</tr>
<tr class="even">
<td>Frontend Development</td>
<td>4 days</td>
<td>React app with wallet integration</td>
</tr>
<tr class="odd">
<td>Accessibility Implementation</td>
<td>2 days</td>
<td>WCAG 2.1 AA compliant interface</td>
</tr>
<tr class="even">
<td>Error Handling</td>
<td>2 days</td>
<td>User-friendly error messages and recovery</td>
</tr>
<tr class="odd">
<td>User Testing</td>
<td>2 days</td>
<td>Feedback and refinements</td>
</tr>
</tbody>
</table>

#### Success Criteria

-   Onboarding flow is intuitive and seamless
-   UI is responsive across devices
-   Accessibility standards met
-   Error handling guides users effectively
-   User testing feedback is positive

### Timeline Summary

<table>
<thead>
<tr class="header">
<th>Phase</th>
<th>Duration</th>
<th>Key Deliverables</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Phase 1: Infrastructure</strong></td>
<td>Weeks 1-2</td>
<td>USDT-PH token, self-hosted facilitator</td>
</tr>
<tr class="even">
<td><strong>Phase 2: Smart Contracts</strong></td>
<td>Weeks 3-4</td>
<td>Escrow contract, HTTP 402 server</td>
</tr>
<tr class="odd">
<td><strong>Phase 3: Frontend</strong></td>
<td>Weeks 5-6</td>
<td>Web2-like UI, user testing complete</td>
</tr>
<tr class="even">
<td><strong>Total Duration</strong></td>
<td><strong>6 Weeks</strong></td>
<td><strong>Complete X402 payment system</strong></td>
</tr>
</tbody>
</table>

Testing Strategy
----------------

### Unit Tests

#### USDT-PH Token Tests

<table>
<thead>
<tr class="header">
<th>Test Category</th>
<th>Test Cases</th>
<th>Coverage</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>ERC-20 Functions</strong></td>
<td>Transfer, approve, transferFrom work correctly</td>
<td>Critical</td>
</tr>
<tr class="even">
<td><strong>EIP-3009 Functions</strong></td>
<td>transferWithAuthorization, receiveWithAuthorization</td>
<td>Critical</td>
</tr>
<tr class="odd">
<td><strong>Signature Verification</strong></td>
<td>Valid signatures accepted, invalid rejected</td>
<td>Critical</td>
</tr>
<tr class="even">
<td><strong>Nonce Management</strong></td>
<td>Replay protection, nonce reuse prevented</td>
<td>Critical</td>
</tr>
<tr class="odd">
<td><strong>Time Bounds</strong></td>
<td>validAfter and validBefore enforced</td>
<td>High</td>
</tr>
<tr class="even">
<td><strong>Domain Separator</strong></td>
<td>Correct chain ID and contract address</td>
<td>Medium</td>
</tr>
</tbody>
</table>

#### Facilitator Tests

<table>
<thead>
<tr class="header">
<th>Test Category</th>
<th>Test Cases</th>
<th>Coverage</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Payment Verification</strong></td>
<td>Valid payments accepted, invalid rejected</td>
<td>Critical</td>
</tr>
<tr class="even">
<td><strong>Signature Validation</strong></td>
<td>Off-chain signature verification</td>
<td>Critical</td>
</tr>
<tr class="odd">
<td><strong>Transaction Submission</strong></td>
<td>Successful submission to Passet Hub</td>
<td>Critical</td>
</tr>
<tr class="even">
<td><strong>Gas Estimation</strong></td>
<td>Accurate PolkaVM resource estimation</td>
<td>High</td>
</tr>
<tr class="odd">
<td><strong>Error Handling</strong></td>
<td>Network errors, contract errors handled</td>
<td>High</td>
</tr>
</tbody>
</table>

### Integration Tests

#### End-to-End X402 Payment Flow

1.  Client requests protected resource
2.  Server responds with HTTP 402 challenge
3.  Client creates EIP-3009 payment signature
4.  Client resubmits with X-PAYMENT header
5.  Server verifies payment via facilitator
6.  Facilitator validates and submits to blockchain
7.  Transaction confirms on Passet Hub
8.  Server delivers resource with settlement proof
9.  Verify tokens transferred correctly
10. Verify nonce marked as used

### Security Tests

<table>
<thead>
<tr class="header">
<th>Attack Vector</th>
<th>Test</th>
<th>Expected Result</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Replay Attack</strong></td>
<td>Reuse same signature/nonce</td>
<td>Second attempt rejected</td>
</tr>
<tr class="even">
<td><strong>Signature Manipulation</strong></td>
<td>Modify payment parameters after signing</td>
<td>Signature verification fails</td>
</tr>
<tr class="odd">
<td><strong>Expired Authorization</strong></td>
<td>Use authorization past validBefore</td>
<td>Rejected as expired</td>
</tr>
<tr class="even">
<td><strong>Premature Authorization</strong></td>
<td>Use authorization before validAfter</td>
<td>Rejected as not yet valid</td>
</tr>
<tr class="odd">
<td><strong>Insufficient Balance</strong></td>
<td>Authorize transfer exceeding balance</td>
<td>Transaction reverts</td>
</tr>
<tr class="even">
<td><strong>Wrong Token</strong></td>
<td>Submit payment with incorrect token</td>
<td>Facilitator rejects</td>
</tr>
</tbody>
</table>

### Performance Tests

#### Key Metrics

-   **Gas Cost:** Measure gas for transferWithAuthorization on PolkaVM
-   **Latency:** Time from payment submission to settlement confirmation
-   **Throughput:** Payments per second the facilitator can process
-   **Reliability:** Success rate under normal and stress conditions
-   **Cost Efficiency:** Compare to alternative payment methods

© 2025 Manus AI | X402 Payment Protocol Architecture & Roadmap for
Passet Hub

This report provides technical guidance for implementing X402 payments
on Passet Hub. Specifications are based on research conducted in
November 2025.
