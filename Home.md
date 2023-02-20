const splToken = require('@solana/spl-token');

// Connect to the Solana cluster
const connection = new solanaWeb3.Connection('https://api.mainnet-beta.solana.com');

// Create a new token account
const token = await splToken.Token.createNewToken(
  connection,
  new splToken.Account(),
  {
    decimals: 8,
    symbol: 'MYCOIN',
    name: 'My Coin',
  }
);

// Mint new coins to a recipient address
await token.mintTo(
  new splToken.PublicKey('recipientAddress'),
  new splToken.Account().publicKey,
  [],
  100000000 // amount of coins to mint
);

// Transfer coins to another address
await token.transfer(
  new splToken.PublicKey('recipientAddress'),
  new splToken.PublicKey('senderAddress'),
  new splToken.Account(),
  [],
  50000000 // amount of coins to transfer
);
