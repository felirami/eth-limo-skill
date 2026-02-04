# Advanced eth.limo Topics

## ENS Subdomains

ENS supports hierarchical naming. If you own `example.eth`, you can create:
- `app.example.eth`
- `docs.example.eth`
- `pay.example.eth`

Each subdomain can have its own contenthash pointing to different dWebsites.

### Wildcard Resolvers

Wildcard resolvers (ENSIP-10) allow dynamic subdomain resolution without individual on-chain records:

```solidity
// Wildcard resolver supports *.yourname.eth
// Single resolver handles all subdomains programmatically
```

## CCIP (Cross-Chain Interoperability Protocol)

eth.limo supports EIP-3668 CCIP-Read for off-chain resolution:
- Reduces gas costs for subdomain management
- Enables L2-based ENS resolution
- Supports cross-chain name resolution

Resources:
- [Unruggable Gateway](https://github.com/unruggable-labs/unruggable-gateways)
- [ENS CCIP-Read Docs](https://docs.ens.domains/resolvers/ccip-read)

## Content Hash Formats

### IPFS CIDv0 vs CIDv1
- **CIDv0**: Starts with `Qm...` (base58, SHA-256)
- **CIDv1**: Starts with `bafy...` (base32, multiformat)

Both are supported. CIDv1 is recommended for new content.

### IPNS Keys
IPNS provides mutable pointers to IPFS content:
```
ipns://k51qzi5uqu5dg...
```
Update the IPNS record without changing ENS contenthash.

### Arweave Transaction IDs
```
ar://AbCdEf123456...
```
Permanent, immutable storage on Arweave network.

### ArNS (Arweave Name System)
```
arns://myarweavename
```
Human-readable names for Arweave content.

## Custom HTTP Headers

For features requiring specific headers (e.g., SharedArrayBuffer), contact eth.limo team on Discord. An ENSIP spec for TXT record-based headers is in development.

## Registry vs Resolver

**ENS Registry**: Core contract mapping names to owners and resolvers
- Stores ownership information
- Points to resolver contracts

**ENS Resolver**: Contract storing records for a name
- Contenthash (for dWebsites)
- Addresses (ETH, BTC, etc.)
- Text records
- ABI data

## DNS Integration

ENS supports importing DNS names via DNSSEC:
- `.com`, `.xyz`, `.art` domains can be used with ENS
- Enables existing domain owners to participate in Web3

## Running Your Own Gateway

Clone and run the eth.limo proxy locally:
```bash
git clone https://github.com/ethlimo/dweb-proxy-api
cd dweb-proxy-api
# Follow README for setup instructions
```

Useful for:
- Development/testing
- Self-hosted infrastructure
- Custom caching policies
