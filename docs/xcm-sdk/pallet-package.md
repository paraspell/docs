# Query which XCM pallet Parachain uses 📦

This functionality allows developers to query the `XCM pallets` that Parachains currently support. 

## Getting Started

You have two options for using this functionality: install it as a standalone package, or use it by directly importing it from XCM SDK (if you already have it installed).

### Standalone Pallet Package
You do not need to have XCM SDK installed for the following functionality. You can also install it as a standalone package and use it separately, which is a good approach for vanilla projects.

**Choose your package manager:**

<PackageManagerSwitch />

<InstallCommand pkg="@paraspell/pallets" />

**Import all of the functionality:**

```ts
import {
  getDefaultPallet,
  getSupportedPallets,
  getPalletIndex,
  PALLETS,
  getNativeAssetsPallet,
  getOtherAssetsPallets
} from '@paraspell/pallets'
```

### Already using XCM SDK

The pallet package is included with the XCM SDK. If you already have the XCM SDK installed, you can directly import the functionality:

<ApiVersionSwitch />

<ImportBlock />


## Get default XCM pallet

The function returns the default XCM pallet for the selected compatible Parachain. The function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getDefaultPallet(chain: TChain)
```

**Example output:**

```json
"XTokens"
```

## Get all supported XCM pallets

The function returns all supported XCM pallets for the selected compatible Parachain. The function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getSupportedPallets(chain: TChain)
```

**Example output:**

```json
[
  "PolkadotXcm",
  "XTokens"
]
```

### Get index of XCM Pallet

The function returns the index of the selected XCM Pallet on the selected Parachain. The function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getPalletIndex(chain: TChain, pallet: TPallet) // For example getPalletIndex('Acala', 'XTokens')
```

**Example output:**

```json
54
```

## Print all supported XCM pallets

This returns all pallets supported by ParaSpell (cross-chain, asset and other pallets) as a constant. If you only need the XCM pallets, you can use `CROSSCHAIN_PALLETS` instead.
```ts
console.log(PALLETS)
```

## Print local pallets for native assets

The following function returns all pallets for local transfers of native assets for a specific chain. The function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getNativeAssetsPallet(chain: TChain)
```

## Print local pallets for foreign assets

The following function returns all pallets for local transfers of foreign assets for a specific chain. The function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getOtherAssetsPallets(chain: TChain)
```