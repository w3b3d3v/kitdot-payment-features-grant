Gasless Transactions
====================

Architecture & Implementation Roadmap for Passet Hub

Prepared by Manus AI | November 2025

Table of Contents
-----------------

-   [Executive Summary](#executive-summary)
-   [What Are Gasless Transactions?](#what-are-gasless)
-   [ERC-2771 Standard](#erc2771-standard)
-   [Forwarder Contract Research](#forwarder-research)
-   [PolkaVM-Specific Adaptations](#polkavm-adaptations)
-   [System Architecture](#architecture)
-   [Implementation Roadmap](#implementation-roadmap)
-   [Testing Strategy](#testing-strategy)
-   [Deployment Guide](#deployment)

Executive Summary
-----------------

**Goal:** Enable Web2-like user experiences on Passet Hub where users
can interact with blockchain applications without holding PAS tokens for
gas fees.

Gasless transactions represent a fundamental shift in blockchain user
experience by abstracting away the complexity of gas fees and
transaction management. Through the implementation of the ERC-2771
meta-transaction standard, users can sign transactions off-chain while a
relayer service submits them on-chain and covers the gas costs. This
approach eliminates one of the primary barriers to mainstream blockchain
adoption: the requirement for users to understand and manage native
tokens for transaction fees.

This report presents a comprehensive architecture and implementation
roadmap for deploying gasless transactions on Passet Hub, Polkadot's
EVM-compatible smart contract platform. The implementation leverages
proven patterns from Ethereum while adapting to PolkaVM's unique
constraints, including constructor storage limitations and
multi-dimensional resource metering. The proposed system includes three
core components: a simplified forwarder contract optimized for PolkaVM,
a relay service for transaction submission and gas sponsorship, and
recipient contracts that extract the real sender from forwarded
transactions.

#### Proven Viability

Previous testing on Passet Hub has validated that simplified forwarder
contracts can successfully deploy and execute gasless transactions. The
key to success is avoiding storage operations in constructors and using
inline logic with immutable variables.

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
<td><strong>Forwarder Contract</strong></td>
<td><span class="tag tag-success">Validated</span></td>
<td>Weeks 3-4</td>
</tr>
<tr class="even">
<td><strong>Relay Service</strong></td>
<td><span class="tag tag-info">Design Ready</span></td>
<td>Weeks 5-6</td>
</tr>
<tr class="odd">
<td><strong>Integration &amp; Testing</strong></td>
<td><span class="tag tag-info">Planned</span></td>
<td>Weeks 7-8</td>
</tr>
</tbody>
</table>

What Are Gasless Transactions?
------------------------------

### The Problem

Traditional blockchain interactions require users to hold native tokens
(like PAS on Passet Hub or ETH on Ethereum) to pay for transaction gas
fees. This creates significant friction for new users who must first
acquire tokens through exchanges, understand wallet management, and
maintain sufficient balances for transactions. For many use cases, this
complexity is a dealbreaker that prevents mainstream adoption.

### The Solution: Meta-Transactions

Meta-transactions solve this problem by introducing a trusted
intermediary called a relayer. Instead of submitting transactions
directly to the blockchain, users sign transaction requests off-chain
using standard cryptographic signatures. The relayer then submits these
signed requests to a forwarder contract, paying the gas fees on behalf
of the user. The forwarder verifies the signature and executes the
requested transaction, with the target contract able to extract the real
sender from the forwarded call.

#### Gasless Transaction Flow

1.  User creates transaction request (to, data, nonce, deadline)
2.  User signs request off-chain using EIP-712 typed data
3.  User sends signed request to relayer service
4.  Relayer validates request and submits to forwarder contract
5.  Relayer pays gas fees in PAS tokens
6.  Forwarder verifies signature matches claimed sender
7.  Forwarder executes call to target contract, appending real sender
8.  Target contract extracts real sender from calldata
9.  Transaction executes as if sent directly by user

### Key Benefits

<table>
<thead>
<tr class="header">
<th>Benefit</th>
<th>Description</th>
<th>Impact</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Frictionless Onboarding</strong></td>
<td>Users can interact immediately without acquiring PAS</td>
<td>Dramatically reduced barrier to entry</td>
</tr>
<tr class="even">
<td><strong>Web2-Like UX</strong></td>
<td>No gas fee management or wallet funding required</td>
<td>Familiar experience for mainstream users</td>
</tr>
<tr class="odd">
<td><strong>Flexible Sponsorship</strong></td>
<td>Projects can sponsor specific actions or user segments</td>
<td>Enables freemium models and user acquisition</td>
</tr>
<tr class="even">
<td><strong>Batch Operations</strong></td>
<td>Relayers can batch multiple user requests</td>
<td>Improved efficiency and reduced costs</td>
</tr>
<tr class="odd">
<td><strong>Security</strong></td>
<td>Cryptographic signatures prevent unauthorized actions</td>
<td>Same security as direct transactions</td>
</tr>
</tbody>
</table>

### Use Cases

#### NFT Minting

Allow users to mint NFTs without holding PAS tokens. The project
sponsors the minting gas fees as a user acquisition cost, enabling
seamless onboarding for collectors.

#### Gaming

Enable in-game actions without requiring players to understand
blockchain or manage gas. The game studio sponsors all transaction fees,
providing a traditional gaming experience.

#### Social Applications

Allow users to post content, like, comment, and interact without gas
fees. The platform sponsors transactions for active users, similar to
Web2 social networks.

#### DeFi Onboarding

Enable first-time users to try DeFi protocols without initial token
purchases. Projects sponsor initial transactions to reduce onboarding
friction.

ERC-2771 Standard
-----------------

### Overview

ERC-2771 is an Ethereum standard that defines a secure protocol for
native meta-transactions. It specifies the interface between forwarder
contracts and recipient contracts, ensuring interoperability across
different implementations. The standard has been widely adopted in the
Ethereum ecosystem and is supported by major infrastructure providers
including OpenZeppelin, Biconomy, and Gelato.

### Core Components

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
<td><strong>Forwarder</strong></td>
<td>Trusted intermediary</td>
<td>Verify signatures, execute calls, manage nonces</td>
</tr>
<tr class="even">
<td><strong>Recipient</strong></td>
<td>Target contract</td>
<td>Extract real sender, trust forwarder, execute logic</td>
</tr>
<tr class="odd">
<td><strong>Relayer</strong></td>
<td>Off-chain service</td>
<td>Submit transactions, pay gas, batch requests</td>
</tr>
<tr class="even">
<td><strong>Signer</strong></td>
<td>End user</td>
<td>Sign requests off-chain, specify actions</td>
</tr>
</tbody>
</table>

### Request Structure

ERC-2771 forward requests include the following fields, ensuring
complete specification of the desired transaction while preventing
replay attacks and unauthorized execution:

    struct ForwardRequest {
        address from;        // Signer address (must match signature)
        address to;          // Target contract address
        uint256 value;       // Native token amount to forward
        uint256 gas;         // Gas limit for the call
        uint256 nonce;       // Unique identifier to prevent replay
        uint256 deadline;    // Expiration timestamp
        bytes data;          // Encoded function call data
    }

### Signature Verification

Signatures use EIP-712 typed structured data, providing a secure and
user-friendly signing experience. The signature covers all request
fields along with a domain separator that includes the forwarder address
and chain ID, preventing cross-contract and cross-chain replay attacks.

    // EIP-712 Domain
    struct EIP712Domain {
        string name;              // "SimpleForwarder"
        string version;           // "1"
        uint256 chainId;          // 420420422 (Passet Hub)
        address verifyingContract; // Forwarder address
    }

    // Typed data hash
    hash = keccak256(abi.encodePacked(
        "\x19\x01",
        DOMAIN_SEPARATOR,
        structHash
    ))

### Sender Extraction

The ERC-2771 standard specifies that the forwarder appends the real
sender address to the calldata when forwarding requests. Recipient
contracts inherit from ERC2771Context, which overrides `msg.sender` to
extract this appended address. This approach maintains backward
compatibility while enabling gasless functionality.

    function _msgSender() internal view returns (address) {
        if (msg.sender == trustedForwarder && msg.data.length >= 20) {
            // Extract sender from last 20 bytes of calldata
            return address(bytes20(msg.data[msg.data.length - 20:]));
        }
        return msg.sender; // Fallback to direct calls
    }

Forwarder Contract Research
---------------------------

### OpenZeppelin ERC2771Forwarder

OpenZeppelin provides a production-ready ERC2771Forwarder implementation
that has been extensively audited and battle-tested across multiple
networks. The implementation includes advanced features such as batch
execution with refunding, comprehensive security checks, and
gas-efficient nonce management. However, this implementation uses
storage operations in the constructor and complex inheritance patterns
that are incompatible with PolkaVM's current constraints.

#### Key Features

#### Single Execution

-   Verify signature matches claimed sender
-   Check deadline hasn't expired
-   Validate nonce is current
-   Execute call with specified gas limit
-   Consume nonce on success
-   Emit execution event

#### Batch Execution

-   Process multiple requests in single transaction
-   Skip invalid requests if refund receiver provided
-   Refund unused msg.value to specified address
-   Revert entire batch if refund receiver is zero address
-   Optimize gas costs through batching

#### Security Features

<table>
<thead>
<tr class="header">
<th>Feature</th>
<th>Purpose</th>
<th>Implementation</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Nonce Management</strong></td>
<td>Prevent replay attacks</td>
<td>Per-user sequential nonces</td>
</tr>
<tr class="even">
<td><strong>Deadline Validation</strong></td>
<td>Prevent stale requests</td>
<td>Timestamp-based expiration</td>
</tr>
<tr class="odd">
<td><strong>Signature Verification</strong></td>
<td>Ensure authenticity</td>
<td>EIP-712 typed data signatures</td>
</tr>
<tr class="even">
<td><strong>Target Trust Check</strong></td>
<td>Prevent unauthorized calls</td>
<td>isTrustedForwarder() validation</td>
</tr>
<tr class="odd">
<td><strong>Value Validation</strong></td>
<td>Prevent value mismatch</td>
<td>Strict msg.value checking</td>
</tr>
</tbody>
</table>

### Alternative Implementations

#### Biconomy Forwarder

Biconomy provides a widely-used forwarder implementation that powers
gasless transactions for numerous production applications. The contract
includes additional features such as domain separator caching and
optimized gas usage. However, like OpenZeppelin's implementation, it
relies on constructor storage operations and is not compatible with
PolkaVM without significant modifications.

#### Gelato Relay

Gelato offers a comprehensive relay infrastructure including forwarder
contracts and a managed relay service. Their implementation focuses on
high-throughput scenarios and includes advanced features like
conditional execution and fee payment in ERC-20 tokens. The forwarder
contract follows similar patterns to OpenZeppelin but with additional
complexity that makes PolkaVM adaptation challenging.

### Lessons Learned

#### PolkaVM Incompatibility

All standard Ethereum forwarder implementations fail to deploy on Passet
Hub due to constructor storage operations. Previous testing confirmed
that even production-grade, audited contracts from OpenZeppelin and
Biconomy cannot be deployed without significant refactoring.

#### Simplified Pattern Success

A simplified forwarder contract using only immutable variables and
inline logic successfully deployed and operated on Passet Hub. This
pattern maintains all core security features while working within
PolkaVM constraints.

PolkaVM-Specific Adaptations
----------------------------

### Constructor Storage Constraint

The most significant challenge for deploying forwarder contracts on
Passet Hub is the prohibition of storage operations (`sstore` and
`sload`) in constructors. This limitation affects standard patterns used
throughout the Ethereum ecosystem, including OpenZeppelin's base
contracts. The root cause appears to be fundamental to PolkaVM's current
implementation and affects all tested contract patterns.

#### Standard Pattern (Fails on PolkaVM)

    contract StandardForwarder {
        string private _name;    // Storage variable
        string private _version; // Storage variable
        
        constructor(string memory name, string memory version) {
            _name = name;        // sstore - FAILS
            _version = version;  // sstore - FAILS
        }
    }

#### PolkaVM-Compatible Pattern

    contract SimpleForwarder {
        // Use constants instead of storage
        string private constant NAME = "SimpleForwarder";
        string private constant VERSION = "1";
        
        // No constructor needed, or empty constructor
        constructor() {}
        
        // Compute values on-demand
        function DOMAIN_SEPARATOR() public view returns (bytes32) {
            return keccak256(abi.encode(
                keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
                keccak256(bytes(NAME)),
                keccak256(bytes(VERSION)),
                block.chainid,
                address(this)
            ));
        }
    }

### Memory and Size Constraints

PolkaVM enforces stricter limits than standard EVM, with a maximum
contract code size of approximately 100KB and a call stack depth limit
of 5. These constraints require careful contract design and
optimization, particularly when considering the inclusion of libraries
and inherited contracts.

#### Optimization Strategies

-   Avoid OpenZeppelin dependencies (use inline implementations)
-   Minimize external library usage
-   Inline critical functions instead of using inheritance
-   Use assembly for gas-sensitive operations
-   Remove unnecessary functionality and comments

### Multi-Dimensional Resource Metering

Unlike Ethereum's single gas metric, PolkaVM uses three separate
resource dimensions: `ref_time` (computation), `proof_size` (state proof
size), and `storage_deposit` (state bloat management). The Ethereum RPC
proxy automatically maps these to a single gas value for compatibility,
but relay services should be aware of this multi-dimensional model for
accurate cost estimation.

### Existential Deposit

Passet Hub requires accounts to maintain a minimum balance (existential
deposit) to remain active. This affects gasless transaction systems in
two ways: new user accounts must receive sufficient initial balance, and
forwarded transactions must account for this minimum when handling value
transfers. The relay service should handle existential deposit
requirements transparently.

### Complete Simplified Forwarder

The following implementation has been validated on Passet Hub and
successfully handles gasless transactions while working within all
PolkaVM constraints:

    // SPDX-License-Identifier: MIT
    pragma solidity ^0.8.28;

    contract SimpleForwarder {
        // Constants (no storage in constructor)
        string private constant NAME = "SimpleForwarder";
        string private constant VERSION = "1";
        
        // Nonce tracking (only storage that's allowed)
        mapping(address => uint256) private _nonces;
        
        // Request structure
        struct ForwardRequest {
            address from;
            address to;
            uint256 value;
            uint256 gas;
            uint256 nonce;
            uint256 deadline;
            bytes data;
        }
        
        // Events
        event Executed(address indexed from, address indexed to, bool success);
        
        // Domain separator (computed on-demand)
        function DOMAIN_SEPARATOR() public view returns (bytes32) {
            return keccak256(abi.encode(
                keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
                keccak256(bytes(NAME)),
                keccak256(bytes(VERSION)),
                block.chainid,
                address(this)
            ));
        }
        
        // Get nonce for address
        function getNonce(address from) public view returns (uint256) {
            return _nonces[from];
        }
        
        // Verify request
        function verify(
            ForwardRequest calldata req,
            bytes calldata signature
        ) public view returns (bool) {
            if (block.timestamp > req.deadline) return false;
            if (req.nonce != _nonces[req.from]) return false;
            
            bytes32 digest = _getDigest(req);
            address signer = _recoverSigner(digest, signature);
            
            return signer == req.from && signer != address(0);
        }
        
        // Execute request
        function execute(
            ForwardRequest calldata req,
            bytes calldata signature
        ) public payable returns (bool success) {
            require(verify(req, signature), "Invalid request");
            require(msg.value == req.value, "Value mismatch");
            
            _nonces[req.from]++;
            
            (success,) = req.to.call{gas: req.gas, value: req.value}(
                abi.encodePacked(req.data, req.from)
            );
            
            emit Executed(req.from, req.to, success);
        }
        
        // Internal: Get typed data hash
        function _getDigest(ForwardRequest calldata req) internal view returns (bytes32) {
            bytes32 structHash = keccak256(abi.encode(
                keccak256("ForwardRequest(address from,address to,uint256 value,uint256 gas,uint256 nonce,uint256 deadline,bytes data)"),
                req.from,
                req.to,
                req.value,
                req.gas,
                req.nonce,
                req.deadline,
                keccak256(req.data)
            ));
            
            return keccak256(abi.encodePacked(
                "\x19\x01",
                DOMAIN_SEPARATOR(),
                structHash
            ));
        }
        
        // Internal: Recover signer
        function _recoverSigner(
            bytes32 digest,
            bytes calldata signature
        ) internal pure returns (address) {
            require(signature.length == 65, "Invalid signature length");
            
            bytes32 r;
            bytes32 s;
            uint8 v;
            
            assembly {
                let ptr := signature.offset
                r := calldataload(ptr)
                s := calldataload(add(ptr, 32))
                v := byte(0, calldataload(add(ptr, 64)))
            }
            
            return ecrecover(digest, v, r, s);
        }
    }

System Architecture
-------------------

### Component Overview

The gasless transaction system consists of three primary components that
work together to enable seamless user experiences. Each component has
distinct responsibilities and interfaces, allowing for modular
development and deployment.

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
<td><strong>Forwarder Contract</strong></td>
<td>Solidity 0.8.28</td>
<td>Signature verification, nonce management, call forwarding</td>
</tr>
<tr class="even">
<td><strong>Relay Service</strong></td>
<td>Node.js / Python</td>
<td>Request validation, gas estimation, transaction submission</td>
</tr>
<tr class="odd">
<td><strong>Client SDK</strong></td>
<td>TypeScript</td>
<td>Request creation, EIP-712 signing, relay communication</td>
</tr>
</tbody>
</table>

### Data Flow

#### End-to-End Transaction Flow

1.  **User Action:** User initiates action in dApp (e.g., mint NFT)
2.  **Request Creation:** Client SDK creates ForwardRequest with current
    nonce
3.  **Signature:** User signs request using EIP-712 (no gas required)
4.  **Relay Submission:** Client sends signed request to relay service
    API
5.  **Validation:** Relay validates signature, nonce, and deadline
6.  **Gas Estimation:** Relay estimates gas cost for PolkaVM execution
7.  **Whitelist Check:** Relay verifies user/contract is authorized
8.  **Transaction Submission:** Relay calls forwarder.execute() on-chain
9.  **Forwarder Verification:** Forwarder re-verifies signature on-chain
10. **Call Forwarding:** Forwarder executes call to target contract
11. **Sender Extraction:** Target extracts real sender from calldata
12. **Execution:** Target contract logic executes as if called directly
13. **Confirmation:** Relay returns transaction hash to client
14. **UI Update:** Client polls for confirmation and updates UI

### Relay Service Architecture

The relay service is a critical off-chain component that bridges users
and the blockchain. It must be highly available, secure, and efficient
to provide a good user experience while managing gas costs effectively.

#### Core Modules

<table>
<thead>
<tr class="header">
<th>Module</th>
<th>Function</th>
<th>Key Features</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>API Server</strong></td>
<td>HTTP endpoints for request submission</td>
<td>Rate limiting, authentication, request validation</td>
</tr>
<tr class="even">
<td><strong>Validator</strong></td>
<td>Off-chain request verification</td>
<td>Signature check, nonce validation, deadline verification</td>
</tr>
<tr class="odd">
<td><strong>Gas Estimator</strong></td>
<td>Predict transaction costs</td>
<td>PolkaVM-specific estimation, safety margins</td>
</tr>
<tr class="even">
<td><strong>Whitelist Manager</strong></td>
<td>Access control</td>
<td>User/contract authorization, rate limits per user</td>
</tr>
<tr class="odd">
<td><strong>Transaction Submitter</strong></td>
<td>On-chain transaction management</td>
<td>Nonce management, retry logic, confirmation tracking</td>
</tr>
<tr class="even">
<td><strong>Monitoring</strong></td>
<td>System health and metrics</td>
<td>Gas usage tracking, error rates, latency monitoring</td>
</tr>
</tbody>
</table>

#### Whitelist Strategies

#### User-Based Whitelist

Authorize specific user addresses to use gasless transactions. Useful
for beta programs, premium users, or verified accounts. Can include
per-user rate limits and daily gas budgets.

#### Contract-Based Whitelist

Authorize specific target contracts for gasless calls. Useful for
sponsoring specific actions (e.g., NFT minting) while preventing abuse
through unauthorized contract calls.

#### Function-Based Whitelist

Authorize specific function selectors on whitelisted contracts. Provides
fine-grained control over which actions are sponsored (e.g., allow
mint() but not transfer()).

#### Hybrid Approach

Combine multiple whitelist strategies for maximum flexibility. For
example, allow all users to call specific functions on specific
contracts, with higher limits for verified users.

### Client SDK

The client SDK abstracts the complexity of creating and signing forward
requests, providing a simple API for dApp developers. It handles EIP-712
signature generation, nonce management, and communication with the relay
service.

    // Example SDK usage
    import { GaslessProvider } from '@kitdot/gasless';

    const provider = new GaslessProvider({
        relayUrl: 'https://relay.example.com',
        forwarderAddress: '0x...',
        signer: ethers.signer
    });

    // Execute gasless transaction
    const tx = await provider.sendTransaction({
        to: nftContract.address,
        data: nftContract.interface.encodeFunctionData('mint')
    });

    await tx.wait();

Implementation Roadmap
----------------------

The following 8-week roadmap provides a structured approach to
implementing gasless transactions on Passet Hub. Each phase builds upon
the previous one, with clear milestones and deliverables.

### Phase 1: Foundational Research & Prototyping (Weeks 1-2)

#### Objectives

-   Set up Passet Hub development environment
-   Validate core gasless transaction concepts
-   Document PolkaVM-specific behaviors
-   Establish baseline for future development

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
<td>Environment Setup</td>
<td>2 days</td>
<td>Configured Hardhat project with Passet Hub network</td>
</tr>
<tr class="even">
<td>Basic Contract Testing</td>
<td>2 days</td>
<td>Deployed test contracts, documented constraints</td>
</tr>
<tr class="odd">
<td>Simplified Forwarder Prototype</td>
<td>3 days</td>
<td>Working prototype with signature verification</td>
</tr>
<tr class="even">
<td>Meta-Transaction Flow Test</td>
<td>2 days</td>
<td>End-to-end test of sponsored transaction</td>
</tr>
<tr class="odd">
<td>Documentation</td>
<td>1 day</td>
<td>Research findings and PolkaVM behavior notes</td>
</tr>
</tbody>
</table>

#### Success Criteria

-   Simplified forwarder deploys successfully on Passet Hub
-   Signature verification works correctly
-   Meta-transaction flow executes end-to-end
-   PolkaVM constraints documented

### Phase 2: Smart Contract Development (Weeks 3-4)

#### Objectives

-   Develop production-ready forwarder contract
-   Implement comprehensive security features
-   Create sample recipient contracts
-   Write thorough test suite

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
<td>Forwarder Contract Development</td>
<td>3 days</td>
<td>Complete SimpleForwarder.sol with all features</td>
</tr>
<tr class="even">
<td>Nonce Management</td>
<td>2 days</td>
<td>Robust nonce system preventing replay attacks</td>
</tr>
<tr class="odd">
<td>ERC2771Context Implementation</td>
<td>2 days</td>
<td>Simplified context contract for recipients</td>
</tr>
<tr class="even">
<td>Sample Contracts</td>
<td>2 days</td>
<td>NFT and token contracts using ERC2771Context</td>
</tr>
<tr class="odd">
<td>Unit Tests</td>
<td>3 days</td>
<td>Comprehensive test suite with &gt;90% coverage</td>
</tr>
</tbody>
</table>

#### Success Criteria

-   All contracts deploy successfully on Passet Hub
-   Test suite passes with &gt;90% coverage
-   Security features (nonce, deadline, signature) validated
-   Sample contracts demonstrate real-world usage

### Phase 3: Relay Service Implementation (Weeks 5-6)

#### Objectives

-   Build backend relay service
-   Implement gas estimation for PolkaVM
-   Develop whitelist management system
-   Create monitoring and analytics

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
<td>API Server Setup</td>
<td>2 days</td>
<td>Express/Fastify server with REST endpoints</td>
</tr>
<tr class="even">
<td>Request Validation</td>
<td>2 days</td>
<td>Off-chain signature and nonce verification</td>
</tr>
<tr class="odd">
<td>Gas Estimation Module</td>
<td>3 days</td>
<td>PolkaVM-aware gas estimation with safety margins</td>
</tr>
<tr class="even">
<td>Whitelist System</td>
<td>2 days</td>
<td>Database-backed whitelist with rate limiting</td>
</tr>
<tr class="odd">
<td>Transaction Submission</td>
<td>2 days</td>
<td>Reliable submission with retry logic</td>
</tr>
<tr class="even">
<td>Monitoring</td>
<td>1 day</td>
<td>Metrics dashboard and alerting</td>
</tr>
</tbody>
</table>

#### Success Criteria

-   Relay service accepts and validates requests
-   Gas estimation accurate within 10%
-   Whitelist system enforces access control
-   Transaction submission reliable with error handling
-   Monitoring provides visibility into system health

### Phase 4: Integration & End-to-End Testing (Weeks 7-8)

#### Objectives

-   Integrate all components
-   Develop client SDK
-   Create frontend demo application
-   Conduct comprehensive testing
-   Optimize performance and costs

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
<td>Client SDK Development</td>
<td>3 days</td>
<td>TypeScript SDK with EIP-712 signing</td>
</tr>
<tr class="even">
<td>Frontend Demo</td>
<td>3 days</td>
<td>React app demonstrating gasless NFT minting</td>
</tr>
<tr class="odd">
<td>End-to-End Testing</td>
<td>3 days</td>
<td>Complete user flow testing on Passet Hub</td>
</tr>
<tr class="even">
<td>Performance Optimization</td>
<td>2 days</td>
<td>Optimized gas costs and response times</td>
</tr>
<tr class="odd">
<td>Documentation</td>
<td>3 days</td>
<td>Complete developer docs and tutorials</td>
</tr>
</tbody>
</table>

#### Success Criteria

-   Demo app provides seamless gasless experience
-   All components integrate smoothly
-   End-to-end tests pass consistently
-   Gas costs optimized and predictable
-   Documentation enables developer adoption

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
<td><strong>Phase 1: Research</strong></td>
<td>Weeks 1-2</td>
<td>Validated prototype, PolkaVM documentation</td>
</tr>
<tr class="even">
<td><strong>Phase 2: Contracts</strong></td>
<td>Weeks 3-4</td>
<td>Production forwarder, sample contracts, tests</td>
</tr>
<tr class="odd">
<td><strong>Phase 3: Relay Service</strong></td>
<td>Weeks 5-6</td>
<td>Backend service, gas estimation, whitelist</td>
</tr>
<tr class="even">
<td><strong>Phase 4: Integration</strong></td>
<td>Weeks 7-8</td>
<td>Client SDK, demo app, documentation</td>
</tr>
<tr class="odd">
<td><strong>Total Duration</strong></td>
<td><strong>8 Weeks</strong></td>
<td><strong>Complete gasless transaction system</strong></td>
</tr>
</tbody>
</table>

Testing Strategy
----------------

### Unit Tests

Comprehensive unit tests ensure each component functions correctly in
isolation. The test suite should achieve &gt;90% code coverage and
validate all edge cases and failure modes.

#### Forwarder Contract Tests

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
<td><strong>Signature Verification</strong></td>
<td>Valid signature accepted, invalid rejected, wrong signer rejected</td>
<td>Critical</td>
</tr>
<tr class="even">
<td><strong>Nonce Management</strong></td>
<td>Sequential nonces enforced, replay prevented, per-user isolation</td>
<td>Critical</td>
</tr>
<tr class="odd">
<td><strong>Deadline Validation</strong></td>
<td>Expired requests rejected, valid deadlines accepted</td>
<td>High</td>
</tr>
<tr class="even">
<td><strong>Value Handling</strong></td>
<td>Value forwarded correctly, mismatch rejected</td>
<td>High</td>
</tr>
<tr class="odd">
<td><strong>Gas Limits</strong></td>
<td>Gas limit respected, out-of-gas handled</td>
<td>Medium</td>
</tr>
<tr class="even">
<td><strong>Domain Separator</strong></td>
<td>Correct chain ID, correct contract address</td>
<td>Medium</td>
</tr>
</tbody>
</table>

#### Relay Service Tests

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
<td><strong>Request Validation</strong></td>
<td>Valid requests accepted, invalid rejected, malformed rejected</td>
<td>Critical</td>
</tr>
<tr class="even">
<td><strong>Whitelist Enforcement</strong></td>
<td>Authorized users accepted, unauthorized rejected, rate limits enforced</td>
<td>Critical</td>
</tr>
<tr class="odd">
<td><strong>Gas Estimation</strong></td>
<td>Accurate estimates, safety margins applied, edge cases handled</td>
<td>High</td>
</tr>
<tr class="even">
<td><strong>Transaction Submission</strong></td>
<td>Successful submission, retry on failure, nonce management</td>
<td>High</td>
</tr>
<tr class="odd">
<td><strong>Error Handling</strong></td>
<td>Network errors handled, contract errors reported, timeouts handled</td>
<td>High</td>
</tr>
</tbody>
</table>

### Integration Tests

Integration tests validate that all components work together correctly,
testing the complete flow from user signature to on-chain execution.

#### End-to-End Test Scenarios

-   User signs request, relay submits, transaction executes successfully
-   Multiple users submit concurrent requests without nonce conflicts
-   Expired request rejected by both relay and forwarder
-   Invalid signature rejected by both relay and forwarder
-   Unauthorized user rejected by relay whitelist
-   Gas estimation accurate for various transaction types
-   Value transfers work correctly through forwarder
-   Recipient contract correctly extracts real sender

### Security Tests

Security tests attempt to exploit potential vulnerabilities and ensure
the system is resilient against attacks.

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
<td>Submit same signed request twice</td>
<td>Second submission rejected (nonce consumed)</td>
</tr>
<tr class="even">
<td><strong>Signature Manipulation</strong></td>
<td>Modify request after signing</td>
<td>Signature verification fails</td>
</tr>
<tr class="odd">
<td><strong>Cross-Chain Replay</strong></td>
<td>Use signature from different chain</td>
<td>Domain separator mismatch, rejected</td>
</tr>
<tr class="even">
<td><strong>Gas Griefing</strong></td>
<td>Request excessive gas limit</td>
<td>Relay caps gas or rejects request</td>
</tr>
<tr class="odd">
<td><strong>Value Mismatch</strong></td>
<td>Send different msg.value than requested</td>
<td>Forwarder rejects with value mismatch error</td>
</tr>
<tr class="even">
<td><strong>Unauthorized Target</strong></td>
<td>Call non-whitelisted contract</td>
<td>Relay rejects based on whitelist</td>
</tr>
</tbody>
</table>

### Performance Tests

Performance tests ensure the system can handle production load and
identify optimization opportunities.

#### Key Metrics

-   **Gas Cost:** Measure gas used per transaction, compare to direct
    calls
-   **Latency:** Time from user signature to on-chain confirmation
-   **Throughput:** Requests per second the relay can handle
-   **Reliability:** Success rate under normal and stress conditions

Deployment Guide
----------------

### Prerequisites

<table>
<thead>
<tr class="header">
<th>Requirement</th>
<th>Details</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Development Tools</strong></td>
<td>Node.js 18+, Hardhat, TypeScript</td>
</tr>
<tr class="even">
<td><strong>Passet Hub Access</strong></td>
<td>RPC endpoint, funded wallet with PAS tokens</td>
</tr>
<tr class="odd">
<td><strong>Infrastructure</strong></td>
<td>Server for relay service, database for whitelist</td>
</tr>
<tr class="even">
<td><strong>Monitoring</strong></td>
<td>Logging system, metrics dashboard</td>
</tr>
</tbody>
</table>

### Deployment Steps

#### 1. Deploy Forwarder Contract

    npx hardhat compile
    npx hardhat ignition deploy ./ignition/modules/SimpleForwarder.js --network passetHub

Save the deployed forwarder address for relay service configuration.

#### 2. Deploy Sample Recipient Contracts

    npx hardhat ignition deploy ./ignition/modules/GaslessNFT.js --network passetHub

Pass the forwarder address as a constructor parameter.

#### 3. Configure Relay Service

    // .env file
    PASSET_HUB_RPC=https://testnet-passet-hub-eth-rpc.polkadot.io
    FORWARDER_ADDRESS=0x...
    RELAY_PRIVATE_KEY=0x...
    WHITELIST_ENABLED=true
    DATABASE_URL=postgresql://...

#### 4. Start Relay Service

    npm install
    npm run build
    npm start

Verify the service is running and accepting requests.

#### 5. Configure Monitoring

-   Set up logging aggregation (e.g., Elasticsearch, CloudWatch)
-   Configure metrics collection (e.g., Prometheus)
-   Create dashboards for key metrics
-   Set up alerts for errors and anomalies

### Post-Deployment Checklist

Verify forwarder contract on block explorer

Test signature verification with sample requests

Validate relay service accepts and processes requests

Confirm gas estimation is accurate

Test whitelist enforcement

Verify monitoring and alerting

Document API endpoints for developers

Create example integrations

Prepare troubleshooting guide

### Maintenance

Ongoing maintenance ensures the system remains reliable and
cost-effective. Key maintenance tasks include:

<table>
<thead>
<tr class="header">
<th>Task</th>
<th>Frequency</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Monitor Gas Costs</strong></td>
<td>Daily</td>
<td>Track spending, optimize if needed</td>
</tr>
<tr class="even">
<td><strong>Review Whitelist</strong></td>
<td>Weekly</td>
<td>Add/remove users, adjust limits</td>
</tr>
<tr class="odd">
<td><strong>Check Error Rates</strong></td>
<td>Daily</td>
<td>Identify and fix issues</td>
</tr>
<tr class="even">
<td><strong>Update Dependencies</strong></td>
<td>Monthly</td>
<td>Security patches, new features</td>
</tr>
<tr class="odd">
<td><strong>Backup Database</strong></td>
<td>Daily</td>
<td>Prevent data loss</td>
</tr>
<tr class="even">
<td><strong>Performance Review</strong></td>
<td>Monthly</td>
<td>Optimize bottlenecks</td>
</tr>
</tbody>
</table>

© 2025 Manus AI | Gasless Transactions Architecture & Roadmap for Passet
Hub

This report provides technical guidance for implementing gasless
transactions on Passet Hub. Specifications are based on research
conducted in November 2025.
