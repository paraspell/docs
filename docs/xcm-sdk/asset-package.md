# Asset 💰 query operations for your front-end
This functionality serves to retrieve asset data from compatible Parachains. Users can retrieve details like `asset decimals`, `registered assets on particular Parachain`, `check if the asset is registered on Parachain` and more.

## Getting Started

You have two options for using the presented functionality. Either you install it as a standalone package or you can use it by directly importing it from XCM SDK (if you have it installed already).

### Standalone Asset Package

You do not need to have XCM SDK installed for the following functionality.
You can install it as a standalone package and use it separately.
This is a good approach for vanilla projects.

**Choose your package manager:**

<PackageManagerSwitch />

<InstallCommand pkg="@paraspell/assets" />

**Import all functionality:**

```ts
import {
  getSupportedDestinations,
  getSupportedAssets,
  getFeeAssets,
  getAssetsObject,
  getRelayChainSymbol,
  getNativeAssets,
  getOtherAssets,
  getAllAssetsSymbols,
  getAssetLocation,
  findAssetInfo,
  findAssetInfoOrThrow
} from '@paraspell/assets'
```

`getParaId` and `getTChain` aren't part of the standalone package. They come with the XCM SDK, so please import them from the SDK as shown below.

### Already Using XCM SDK

The asset package is included with the XCM SDK.  
If you already have the SDK installed, you can directly import the functionality:

<ApiVersionSwitch />

<AssetsImportBlock />

## Query asset paths
The following query lets you query paths that should be supported for a specific asset related to the origin chain. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.

::: warning
This query is only informative. It checks whether the asset is supported on the destination chains, but it does not yet check whether HRMP channels are open between them. To make sure your transfer will succeed, please always verify it with [dry run](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#dry-run) or [dry run preview](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#dry-run-preview).
:::

```ts
getSupportedDestinations(TChain, CURRENCY)
```

**Example output:**
```json
[
  "Acala",
  "BifrostPolkadot",
  "Hydration",
  "Pendulum"
]
```

## Query assets supported between chains
The following query lets you query assets supported between two selected Parachains. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getSupportedAssets(TChain, TChain)
```

**Example output**

::: details An example of output for Acala and Astar as input

```json
[
  {
    "symbol": "ACA",
    "decimals": 12,
    "existentialDeposit": "100000000000",
    "location": {
      "parents": 1,
      "interior": {
        "X2": [
          {
            "Parachain": 2000
          },
          {
            "GeneralKey": {
              "length": 2,
              "data": "0x0000000000000000000000000000000000000000000000000000000000000000"
            }
          }
        ]
      }
    },
    "isNative": true
  },
  {
    "symbol": "aSEED",
    "decimals": 12,
    "existentialDeposit": "100000000000",
    "location": {
      "parents": 1,
      "interior": {
        "X2": [
          {
            "Parachain": 2000
          },
          {
            "GeneralKey": {
              "length": 2,
              "data": "0x0001000000000000000000000000000000000000000000000000000000000000"
            }
          }
        ]
      }
    },
    "isNative": true
  },
  {
    "symbol": "LDOT",
    "decimals": 10,
    "existentialDeposit": "500000000",
    "location": {
      "parents": 1,
      "interior": {
        "X2": [
          {
            "Parachain": 2000
          },
          {
            "GeneralKey": {
              "length": 2,
              "data": "0x0003000000000000000000000000000000000000000000000000000000000000"
            }
          }
        ]
      }
    },
    "isNative": true
  },
  {
    "symbol": "DOT",
    "decimals": 10,
    "existentialDeposit": "100000000",
    "location": {
      "parents": 1,
      "interior": {
        "Here": null
      }
    },
    "isNative": true
  },
  {
    "symbol": "UNQ",
    "decimals": 18,
    "existentialDeposit": "1250000000000000000",
    "assetId": "10",
    "location": {
      "parents": 1,
      "interior": {
        "X1": [
          {
            "Parachain": 2037
          }
        ]
      }
    }
  },
  {
    "symbol": "USDC",
    "decimals": 6,
    "existentialDeposit": "10000",
    "assetId": "14",
    "location": {
      "parents": 1,
      "interior": {
        "X3": [
          {
            "Parachain": 1000
          },
          {
            "PalletInstance": 50
          },
          {
            "GeneralIndex": 1337
          }
        ]
      }
    }
  },
  {
    "symbol": "EQD",
    "decimals": 9,
    "existentialDeposit": "1000000000",
    "assetId": "8",
    "location": {
      "parents": 1,
      "interior": {
        "X2": [
          {
            "Parachain": 2011
          },
          {
            "GeneralKey": {
              "length": 3,
              "data": "0x6571640000000000000000000000000000000000000000000000000000000000"
            }
          }
        ]
      }
    }
  },
  {
    "symbol": "INTR",
    "decimals": 10,
    "existentialDeposit": "1000000000",
    "assetId": "4",
    "location": {
      "parents": 1,
      "interior": {
        "X2": [
          {
            "Parachain": 2032
          },
          {
            "GeneralKey": {
              "length": 2,
              "data": "0x0002000000000000000000000000000000000000000000000000000000000000"
            }
          }
        ]
      }
    }
  },
  {
    "symbol": "ASTR",
    "decimals": 18,
    "existentialDeposit": "100000000000000000",
    "assetId": "2",
    "location": {
      "parents": 1,
      "interior": {
        "X1": [
          {
            "Parachain": 2006
          }
        ]
      }
    }
  },
  {
    "symbol": "PHA",
    "decimals": 12,
    "existentialDeposit": "100000000000",
    "assetId": "9",
    "location": {
      "parents": 1,
      "interior": {
        "X1": [
          {
            "Parachain": 2035
          }
        ]
      }
    }
  },
  {
    "symbol": "GLMR",
    "decimals": 18,
    "existentialDeposit": "100000000000000000",
    "assetId": "0",
    "location": {
      "parents": 1,
      "interior": {
        "X2": [
          {
            "Parachain": 2004
          },
          {
            "PalletInstance": 10
          }
        ]
      }
    }
  },
  {
    "symbol": "HDX",
    "decimals": 12,
    "existentialDeposit": "78438200000000",
    "assetId": "17",
    "location": {
      "parents": 1,
      "interior": {
        "X2": [
          {
            "Parachain": 2034
          },
          {
            "GeneralIndex": 0
          }
        ]
      }
    }
  },
  {
    "symbol": "PINK",
    "decimals": 10,
    "existentialDeposit": "1000000000",
    "assetId": "13",
    "location": {
      "parents": 1,
      "interior": {
        "X3": [
          {
            "Parachain": 1000
          },
          {
            "PalletInstance": 50
          },
          {
            "GeneralIndex": 23
          }
        ]
      }
    }
  },
  {
    "symbol": "USDT",
    "decimals": 6,
    "existentialDeposit": "10000",
    "assetId": "12",
    "location": {
      "parents": 1,
      "interior": {
        "X3": [
          {
            "Parachain": 1000
          },
          {
            "PalletInstance": 50
          },
          {
            "GeneralIndex": 1984
          }
        ]
      }
    }
  },
  {
    "symbol": "EQ",
    "decimals": 9,
    "existentialDeposit": "1000000000",
    "assetId": "7",
    "location": {
      "parents": 1,
      "interior": {
        "X1": [
          {
            "Parachain": 2011
          }
        ]
      }
    }
  },
  {
    "symbol": "IBTC",
    "decimals": 8,
    "existentialDeposit": "100",
    "assetId": "3",
    "location": {
      "parents": 1,
      "interior": {
        "X2": [
          {
            "Parachain": 2032
          },
          {
            "GeneralKey": {
              "length": 2,
              "data": "0x0001000000000000000000000000000000000000000000000000000000000000"
            }
          }
        ]
      }
    }
  }
]
```
:::

## Query fee assets
This function returns `assets object` from `assets.json` for `particular Parachain` for assets that have the `isFeeAsset` property. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getFeeAssets(TChain)
```

**Example output:**

```json
[
  {
    "isNative": true,
    "symbol": "ACA",
    "decimals": 12,
    "existentialDeposit": "100000000000",
    "location": {
      "parents": 1,
      "interior": {
        "X2": [
          {
            "Parachain": 2000
          },
          {
            "GeneralKey": {
              "length": 2,
              "data": "0x0000000000000000000000000000000000000000000000000000000000000000"
            }
          }
        ]
      }
    }
  }
]
```

## Convert id or symbol to location
Get the location for an asset id or symbol. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getAssetLocation(TChain, { symbol: symbol } | { id: assetId })
```

**Example output:**

```json
{
  "parents": 1,
  "interior": {
    "Here": null
  }
}
```

## Query assets object
This function returns `assets object` from `assets.json` for `particular Parachain` including information about `native` and `foreign` assets. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getAssetsObject(TChain)
```

**Example output**

::: details An example of output for Ajuna as input

```json
{
  "relaychainSymbol": "DOT",
  "nativeAssetSymbol": "AJUN",
  "isEVM": false,
  "ss58Prefix": 1328,
  "supportsDryRunApi": true,
  "supportsXcmPaymentApi": true,
  "assets": [
    {
      "symbol": "AJUN",
      "isNative": true,
      "decimals": 12,
      "existentialDeposit": "1000000000",
      "location": {
        "parents": 1,
        "interior": {
          "X1": [
            {
              "Parachain": 2051
            }
          ]
        }
      }
    },
    {
      "assetId": "0",
      "symbol": "DOT",
      "decimals": 10,
      "existentialDeposit": "1000000000",
      "location": {
        "parents": 1,
        "interior": {
          "Here": null
        }
      },
      "isFeeAsset": true
    },
    {
      "assetId": "847713",
      "symbol": "DMOG",
      "decimals": 12,
      "existentialDeposit": "10000000000"
    },
    {
      "assetId": "1984",
      "symbol": "USDt",
      "decimals": 6,
      "existentialDeposit": "10000",
      "location": {
        "parents": 1,
        "interior": {
          "X3": [
            {
              "Parachain": 1000
            },
            {
              "PalletInstance": 50
            },
            {
              "GeneralIndex": 1984
            }
          ]
        }
      }
    },
    {
      "assetId": "1337",
      "symbol": "USDC",
      "decimals": 6,
      "existentialDeposit": "10000",
      "location": {
        "parents": 1,
        "interior": {
          "X3": [
            {
              "Parachain": 1000
            },
            {
              "PalletInstance": 50
            },
            {
              "GeneralIndex": 1337
            }
          ]
        }
      }
    }
  ]
}
```

:::

## Query Relay chain asset symbol
This function returns the `symbol` of the Relay chain for a particular Parachain. Either `DOT` or `KSM` or `WND` or `PAS`. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getRelayChainSymbol(TChain)
```

**Example output:**

```json
"DOT"
```

## Query native assets
This function returns an object array of `native` assets for a particular Parachain. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getNativeAssets(TChain)
```

**Example output:**

```json
[
  {
    "symbol": "ASTR",
    "isNative": true,
    "decimals": 18,
    "existentialDeposit": "1000000",
    "location": {
      "parents": 1,
      "interior": {
        "X1": [
          {
            "Parachain": 2006
          }
        ]
      }
    }
  }
]
```

## Query foreign assets
This function returns an object array of foreign assets for a particular Parachain. Each object has symbol and assetId properties. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getOtherAssets(TChain)
```

**Example output**

::: details An example of output for Darwinia as input

```json
[
  {
    "assetId": "1027",
    "symbol": "ahUSDT",
    "decimals": 6,
    "location": {
      "parents": 1,
      "interior": {
        "X3": [
          {
            "Parachain": 1000
          },
          {
            "PalletInstance": 50
          },
          {
            "GeneralIndex": 1984
          }
        ]
      }
    },
    "existentialDeposit": "1",
    "isFeeAsset": true
  },
  {
    "assetId": "1026",
    "symbol": "KTON",
    "decimals": 18,
    "existentialDeposit": "1"
  },
  {
    "assetId": "1028",
    "symbol": "ahPINK",
    "decimals": 10,
    "location": {
      "parents": 1,
      "interior": {
        "X3": [
          {
            "Parachain": 1000
          },
          {
            "PalletInstance": 50
          },
          {
            "GeneralIndex": 23
          }
        ]
      }
    },
    "existentialDeposit": "1"
  },
  {
    "assetId": "1029",
    "symbol": "DOT",
    "decimals": 10,
    "location": {
      "parents": 1,
      "interior": {
        "Here": null
      }
    },
    "existentialDeposit": "1",
    "isFeeAsset": true
  }
]
```

:::

## Query all asset symbols
This function returns a string array of all asset symbols for a specific Parachain. (Native and foreign assets are merged into a single array). Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getAllAssetsSymbols(TChain)
```

**Example output:**

```json
[
  "BNC",
  "vBNC",
  "IBTC",
  "MANTA",
  "WETH",
  "DOT",
  "USDT",
  "USDC",
  "DED",
  "PINK",
  "GLMR",
  "vGLMR",
  "BNCS",
  "vMANTA",
  "PEN",
  "vASTR",
  "vDOT",
  "INTR",
  "ETH",
  "vFIL",
  "FIL",
  "ASTR",
  "vsDOT"
]
```

## Query asset support
The function checks if a Parachain supports a particular asset. Returns an asset object or null. `Destination` parameter is optional and should be set to Ethereum when using Snowbridge assets. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.

```ts
findAssetInfo(TChain, CURRENCY, DESTINATION?)
```

**Example output:**

```json
{
  "assetId": "1000771",
  "symbol": "KSM",
  "decimals": 12,
  "existentialDeposit": "313283208",
  "location": {
    "parents": 2,
    "interior": {
      "X1": [
        {
          "GlobalConsensus": {
            "kusama": null
          }
        }
      ]
    }
  },
  "isFeeAsset": true
}
```


## Query asset support II
The function checks if a Parachain supports a particular asset. Returns an asset object or error. `Destination` parameter is optional and should be set to Ethereum when using Snowbridge assets. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.

```ts
findAssetInfoOrThrow(TChain, CURRENCY, DESTINATION?)
```

**Example output:**

```json
{
  "assetId": "1000771",
  "symbol": "KSM",
  "decimals": 12,
  "existentialDeposit": "313283208",
  "location": {
    "parents": 2,
    "interior": {
      "X1": [
        {
          "GlobalConsensus": {
            "kusama": null
          }
        }
      ]
    }
  },
  "isFeeAsset": true
}
```

## Query Parachain ID
The function returns a specific Parachain id. Function uses [TChain](https://paraspell.github.io/docs/xcm-sdk/send-xcm.html#import-chains-as-types) types.
```ts
getParaId(TChain)
```

**Example output:**

```json
2000
```

## Query Parachain name
Function to get a specific TChain from a Parachain id. 
```ts
getTChain(paraId: number, ecosystem: 'Polkadot' | 'Kusama' | 'Paseo' | 'Westend' | 'Ethereum') // When Ethereum ecosystem is selected please fill ParachainID as 1 to select Ethereum.
```

**Example output:**

```json
"Astar"
```
