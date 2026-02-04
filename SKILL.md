---
name: eth-limo
description: Access and deploy decentralized websites using eth.limo gateway with ENS domains. Use when working with ENS names, dWebsites, IPFS/IPNS/Arweave/Swarm content hosting, or when users need to access or publish content on the decentralized web via .eth domains.
license: MIT
metadata:
  author: felirami
  version: "1.0.0"
---

# eth.limo Gateway Skill

eth.limo is a privacy-preserving gateway that resolves ENS (Ethereum Name Service) names to decentralized storage content (IPFS, IPNS, Arweave, Swarm). It bridges Web2 browsers to Web3 content.

## Quick Access

To access any ENS domain's decentralized content, append `.limo` to the domain:
- `vitalik.eth` → `vitalik.eth.limo`
- `uniswap.eth` → `uniswap.eth.limo`

Works in any browser without extensions or special configuration.

## Supported Storage Protocols

| Protocol | Content Hash Prefix | Example |
|----------|-------------------|---------|
| IPFS | `ipfs://` | `ipfs://QmTz...XiT` |
| IPNS | `ipns://` | `ipns://k51...` |
| Arweave | `ar://` | `ar://abc123...` |
| Swarm | `bzz://` | `bzz://abc123...` |
| ArNS | `arns://` | `arns://myname` |

## How to Deploy a dWebsite

### Step 1: Upload content to decentralized storage

**For IPFS (most common):**
```bash
# Using IPFS CLI
ipfs add -r ./your-website-folder
# Returns: QmYourContentHash

# Or use pinning services:
# - Pinata (https://pinata.cloud)
# - Fleek (https://fleek.co)
# - web3.storage (https://web3.storage)
```

**For Arweave:**
```bash
# Using arkb CLI
arkb deploy ./your-website-folder
```

### Step 2: Set ENS Content Hash

1. Go to [ENS Manager App](https://app.ens.domains/)
2. Connect wallet that owns/manages the ENS name
3. Click on your ENS name → Records tab → Edit Records
4. Go to "Other" tab
5. In the Content field, enter your content hash:
   - For IPFS: `ipfs://QmYourContentHash`
   - For IPNS: `ipns://k51qzi5uqu5d...`
   - For Arweave: `ar://yourArweaveId`
6. Click Save and confirm the transaction

### Step 3: Access your site

After transaction confirms (and up to 5 min cache), visit:
`yourname.eth.limo`

## Gateway Features

- **HTTPS Certificates**: Auto-generated on demand for all subdomains
- **Caching**: 5-minute cache on all content
- **Privacy**: All logs are fully anonymized
- **Security**: TLSv1.3 encryption, strong origin isolation
- **CCIP Support**: Off-chain resolution via EIP-3668

## Supported Domains

- `*.eth.limo` - Ethereum ENS names
- `*.gno.limo` - Gnosis Chain names

## Common Tasks

### Check if an ENS name has content configured
```bash
# Using curl to test
curl -I https://yourname.eth.limo

# 200 = content exists
# 404 = no content hash set or content not found
```

### Debug resolution issues
1. Verify ENS name has a resolver set at app.ens.domains
2. Check contenthash record is properly formatted
3. Ensure content is pinned/available on the storage network
4. Wait up to 5 minutes for cache to clear

## Additional Resources

- [eth.limo Documentation](https://eth-limo.gitbook.io/documentation/)
- [ENS Documentation](https://docs.ens.domains/)
- [Local Gateway Setup](https://github.com/ethlimo/dweb-proxy-api)
- [Discord Support](https://discord.gg/zf8NxW94rB)

See [references/ADVANCED.md](references/ADVANCED.md) for information on subdomains, CCIP, and custom resolvers.
