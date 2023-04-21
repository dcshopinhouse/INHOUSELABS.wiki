This page details all necessary precautions and information all DAO members should know in order to safely operate in the web3 world.

**Wallet Safety**

_**BEWARE: NEVER share your wallet private keys, seed phrases, or secret recovery phrases, in any situation.**_

Do not share them with other community members, or anywhere on Discord or any other tool. If members of the DAO request for them, or links from websites, this should be reported.

Be cautious when connecting to dApps as some of them will try to trick you into handing over your private keys or seed(recovery) phrase.

[What is a recovery phrase? - Coinbase](https://www.coinbase.com/learn/crypto-basics/what-is-a-seed-phrase)

_**BEWARE: MetaMask shares a seed phrase behind the scenes. If one account is compromised, so are all the others in the wallet.**_

Web3 wallets manage blockchain accounts, which each have their own unique address. Accounts are comprised of a cryptographic key pair, one public, one private. The public key is generated from a private key and the address is derived from the public key.

![](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F5tQ3ckxDJrCypzqAWezE%2Fuploads%2FqtxnQO3v62TLXX8HOmwQ%2FScreen%20Shot%202022-07-13%20at%202.45.40%20PM.png?alt=media&token=077e9551-4f1a-4955-8486-a8e82951b439)

When you create an account in MetaMask, it uses the same private key to generate the public key and addresses of all the accounts created within the wallet. If a malicious actor were to get a hold of your seed phrase or private key, they could use it to sign transactions for any account they'd like. In practice, they could drain all assets in all of your accounts.

![](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F5tQ3ckxDJrCypzqAWezE%2Fuploads%2F72wnrtSzVLu6z2UmeuA9%2FScreen%20Shot%202022-07-13%20at%202.52.37%20PM.png?alt=media&token=b34f72e7-22fc-40ef-b6b3-6d68ff5a0d9b)

Since accounts are comprised of public/private key pairs, if you lose your seed phrase you will not be able to sign transactions for your account, meaning your assets are essentially frozen. In addition, most wallets (i.e. apps allowing you to interact with your account) require your seed phrase for login, so you will not be able to access these either. Make sure you backup your seed phrases and private keys!

_**TIP - Custodial vs non-custodial wallets**_

When you keep your assets in a centralized exchange like Coinbase (not Coinbase Wallet, which is a separate product), the account you use is considered a custodial wallet because they create the account and manage the private key on your behalf. This increases ease of use for users, however, it means you don't fully control your assets.

Non-custodial wallets are those where you bear the responsibility of keeping track of your seed phrase/private key. And if you lose them, you can no longer access your assets. Non-custodial wallets give you full control of your crypto assets, as well as full responsibility.

_**TIP: Hardware wallets are safest**_

Since private keys are used for signing transactions from your account, keeping them safe is of the utmost importance. The best way to do this is by using a hardware wallet (aka "cold storage"). Hardware wallets like [Ledger](https://www.ledger.com/) and [SafePal](https://safepal.io/) store your private key completely offline on a device with no WiFi, Bluetooth or NFC connection. Using mobile/desktop wallets, you can authenticate (ex: scanning QR codes) and interact with the wallet while still keeping the private key off the device.
Mobile and desktop wallets offer more ease of use, however, they store their private keys on the given device, meaning a bad actor could gain access to your private key via an internet exploit whereas hardware wallets are not susceptible to this.

_**TIP: When minting NFTs, use an isolated "burner" wallet to make the purchase**_

When participating in a public mint on an NFT project's website, you usually connect, click the "Mint" button and sign a transaction to purchase your token. However, when you do this, you don't know necessarily know what you're signing off on. Because of this, it's a good idea to use an isolated "burner" wallet for these types of on-chain activities. Doing so isolates your main holdings and protects them from malicious behavior. Put enough money to pay for the NFT and cover gas costs, but nothing more.

Because the blockchain is a public ledger, you could technically audit every smart contract you interact with and audit it for malicious code. This, however, would require you to be able to (or even want to) be able to read code. Burner wallets allow you to interact with smart contracts freely while minimizing your risk/exposure.

_**TIP: Consider using a multi-signature wallet like Argent or Gnosis Safe**_

Multi-sig wallets offer an extra layer of security as they require multiple private keys to sign a single transaction. This way, for a malicious actor to transact with the blockchain, they would need to gain access to multiple accounts in order to use them all as signers.

Many DAOs, including IN-HOUSE Labs, use Gnosis Safe to manage their treasuries and have core members' accounts act as signers. For personal use, Argent also allows you to confirm transactions via SMS and email.

_**TIP: Consider using a recovery wallet**_

If you've lost your seed phrase, you'd be far from the first to do so! But losing access to your assets is a hard lesson to learn.

Some wallets like Argent manage your funds in a smart contract as opposed to on your device. Because of this, they are able to offer ways to recover your account so you don't have to worry about using your seed phrase.

**Scammers on Discord**

BE EXTRA CAREFUL with DMs (Direct Messages) on Discord and links you may find.

Discord is known to be flooded with scams and spam bots that send you DMs with dangerous links.

IH Labs uses Discord Bots for various automated tasks in Discord (like verifying your NFT, communicating with the Resource Base, etc.). There are bots who may look like or act like the bots that we use, so proceed with extra caution.

If you are unsure at any point in time, do not hesitate to post a screenshot of your DM to #get-help in Discord.

If you are believe you have been DM'd with a scam, post it to #report-scams in Discord.