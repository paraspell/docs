<script setup>
import SdkImportBlock from './SdkImportBlock.vue'

const names = [
  'getSupportedDestinations',
  'getSupportedAssets',
  'getFeeAssets',
  'getAssetsObject',
  'getRelayChainSymbol',
  'getNativeAssets',
  'getOtherAssets',
  'getAllAssetsSymbols',
  'getParaId',
  'getTChain',
  'getAssetLocation',
  'TParachain',
  'TRelaychain',
  'TSubstrateChain',
  'TExternalChain',
  'TChain',
  'findAssetInfo',
  'findAssetInfoOrThrow'
]
</script>

<template>
  <SdkImportBlock :names="names" />
</template>
