You would never want to do this unless the mint went rogue. If a mint is acting douchy they're disconnected from the network until they solve the problem.
Every transaction in VIVA has an A side and a B side.
The A side is kept local by the mint, the B side is broadcast.
  
When you have an error with your balance, you just challenge the mint and the mint has to demonstrate to the network a valid list of A sides that match all of the B sides it claims effect your account.
If the mint cannot, then the mint owner's balance plus a penalty is debited by the network and your balance is restored.
It's done this way for a number of reasons.
First off, losing access to all your money because you lose a single file is just bullshit. Your money belongs to you and you should be able to use it however and whenever you want. By having a "wallet file", that contains all your keys, if you lose that file you lose your coins. So we just don't do it that way.
Instead you have a "master key" you create. This key is constructed using a number of factors you aren't apt to lose track of.
This master key is then used to create an "ident" certificate within the network.
The ident certificate keeps a list of keys that are valid for you and any limits on said keys. Example you can have a "pocket change" key that is only valid for transactions up to a certain amount. Or you can have keys that are valid for only a certain number of days. And even keys that are only valid in conjunction with some other factor.
Your ident certificate is kept local and each mint uses it to derive an "in house key". This in house key is multi-factor the mint has one half and you have the other half. This other half is a combination or PIN you set. The PIN is hashed using a PBKDF that is memory and CPU hard, which makes it intractable to brute force. And that forms the other side of the key.
Both signatures, yours and the mints are required for any A side that results in a debit, or to authorize a contract.