### WIP
The project is being seriously reworked at the moment. The following API may change.
For now, the wallets added directly to Reef Knot are getting on Lido projects too. Therefore, an approval from Lido business development team is needed before adding a new wallet.

## Adding an "injected" EIP-1193 wallet

#### 1. Setup
Check the Reef Knot [README](https://github.com/lidofinance/reef-knot/blob/main/README.md) and set up the project.
After that, you can run `yarn dev` to launch the `demo-react` app, which demonstrates the wallet connection modal and some debug information.

#### 2. Directories
We are interested in 2 directories in the `packages` directory:
- `wallets` contains wallet adapters. An adapter is a package, which contains a declaration of a wallet and everything it needs.
- `wallets-list` contains `@reef-knot/wallets-list` package, which is a list of supported and recommended wallets for a specific blockchain.

#### 3. Wallet Adapter
1. Add a directory for your adapter to the `packages/wallets` dir, name it after your wallet's name.
2. Check the existing adapters into the `packages/wallets` dir. Use one as a sample – copy the following files: `tsconfig.json`, `package.json`, `rollup.config.js`, `src/custom.d.ts` and paste into your adapter's directory.
3. Update the `name` field in the `package.json` file. Use the `@reef-knot/wallet-adapter-<WALLET_NAME>` template. Set the version to `0.0.0`.
4. Add `src` dir with `index.ts` in it. It must export a Wallet Adapter, which basically looks like this:
```typescript
import { WalletAdapterType } from '@reef-knot/core-react';
export const WalletNameHere: WalletAdapterType = () => ({
  walletName: '<wallet name>',
  walletId: '<unique ID based on wallet name>',
  ...
});
```
You will find a description of all the required fields in `WalletAdapterType`.

#### 4. Wallet Icon
- Wallet icon is an SVG file stored in the adapter. It is recommended to put it in a separate `src/icons` dir.  
- `*.svg` files are turned into React Components by [svgr](https://react-svgr.com/) and [@svgr/rollup](https://www.npmjs.com/package/@svgr/rollup).  
- Reef Knot uses circle icons at the moment, check other adapters for an example.  
- You may want to add 2 icons: for dark and light color themes, or use the same icon for both cases.

#### 5. Wallets List
To arrive in the wallet connection modal, your wallet must be added to `@reef-knot/wallets-list`.
Open `packages/wallets-list/src/ethereum.ts`, import your Wallet Adapter and add to the list.