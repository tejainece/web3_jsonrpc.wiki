# Parsing topics field

The format of an ERC20 transfer log is Transfer(address from, address to, uint256 value). When you take the keccak hash for Transfer(address,address,uint256), you get 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef for the topic, as shown in the response above.

The next two value in that log are the from and to addresses respectively, packed as normal for ETH (zero padded until 32 bytes). Lastly, the data within the log is the value of the ERC20 token that was transferred (BAT in this example).

The address that emits the log, 0x0d8775f648430679a709e98d2b0cb6250d2887ef in this case, is the token contract.

[Parsing topic field](https://stackoverflow.com/questions/52222758/erc20-tokens-transferred-information-from-transaction-hash)
[Parsing topics and data field](https://ethereum.stackexchange.com/questions/12553/understanding-logs-and-log-blooms/12587)
