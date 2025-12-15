# Vault Key - Secure Hardware Wallet Interface

## Overview

Vault Key is a web-based hardware wallet interface that provides secure cryptocurrency management across multiple blockchain networks. The application simulates and connects to hardware wallet devices (Ledger, Raspberry Pi Pico, or software-based) to manage cryptocurrency wallets, sign transactions, and interact with decentralized applications (dApps) via WalletConnect.

The project is a full-stack TypeScript application with a React frontend and Express backend, designed to run on Replit with PostgreSQL database support.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: React Context API for wallet state, TanStack Query for server state
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens and CSS variables for theming (light/dark mode)
- **Build Tool**: Vite with custom plugins for Replit integration

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **API Pattern**: RESTful routes registered in `server/routes.ts`
- **Static Serving**: Production builds served from `dist/public`
- **Development**: Vite dev server with HMR proxied through Express

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM
- **Schema**: Defined in `shared/schema.ts` using Zod for validation
- **Client Storage**: IndexedDB via `client-storage.ts` for wallet data, transactions, and custom tokens
- **Migrations**: Drizzle Kit for database schema management (`drizzle.config.ts`)

### Wallet Integration
- **Hardware Support**: Ledger devices via WebHID API (`@ledgerhq/hw-transport-webhid`)
- **Raspberry Pi Pico**: Web Serial API for custom hardware wallet communication
- **Software Wallet**: Browser-based encrypted seed storage with PBKDF2 key derivation
- **Multi-Chain**: BIP44 derivation paths for ETH, BTC, SOL, and other chains

### Key Services
- **Blockchain**: Ethers.js for EVM chain interactions (balance queries, transaction broadcasting)
- **WalletConnect**: Web3Wallet SDK for dApp connections
- **Price Data**: DeFi Llama API with fallback pricing
- **Transaction History**: Block explorer API integration per chain

### Security Model
- PIN-based wallet unlocking with SHA-256 hashing
- Session timeout for automatic locking
- Encrypted seed phrase storage (AES-GCM)
- Hardware device signing for transaction authorization

### Soft Wallet Setup Flow
The soft wallet creation wizard includes these steps:
1. **Select Chains** - Choose blockchain networks (ETH, BTC, SOL pre-selected by default)
2. **Choose** - Select 12 or 24 word recovery phrase
3. **Display** - Show generated recovery phrase to user
4. **Confirm** - User confirms backup of recovery phrase
5. **PIN** - Create a 4-6 digit PIN for wallet protection (final step)

Wallets are only created for selected chains, allowing users to start with a minimal set and add more chains later via the "Add Chain" feature in the dashboard.

## External Dependencies

### Blockchain & Crypto
- **@ledgerhq/hw-app-eth**: Ledger Ethereum app communication
- **@ledgerhq/hw-transport-webhid**: WebHID transport for Ledger devices
- **ethers**: Ethereum library for wallet derivation and RPC calls
- **@walletconnect/web3wallet**: WalletConnect v2 protocol support
- **tweetnacl**: Ed25519 signing for Solana
- **bs58**: Base58 encoding for Solana addresses
- **blakejs**: Blake2b hashing for Polkadot addresses

### Database
- **drizzle-orm**: TypeScript ORM for PostgreSQL
- **drizzle-kit**: Migration and schema tooling
- **pg**: PostgreSQL client (added when database is provisioned)

### UI Framework
- **@radix-ui/***: Accessible UI primitives (dialog, dropdown, tabs, etc.)
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Component variant management
- **lucide-react**: Icon library
- **react-icons**: Additional cryptocurrency icons

### API & Data
- **@tanstack/react-query**: Server state management and caching
- **zod**: Schema validation for API payloads and forms
- **qrcode.react**: QR code generation for wallet addresses