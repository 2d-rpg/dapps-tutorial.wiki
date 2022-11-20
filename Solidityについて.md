# Solidity

## Contract

## Contract生成手順

1. Contractコード作成
2. コンパイル
    - binaryとJSON ABIを取得できる
3. 以下のコマンドで作成
```typescript
var bin = "0x6060604052341561000f57600080fd5b60d38061001d6000396000f3006060604052600436106049576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806360fe47b114604e5780636d4ce63c14606e575b600080fd5b3415605857600080fd5b606c60048080359060200190919050506094565b005b3415607857600080fd5b607e609e565b6040518082815260200191505060405180910390f35b8060008190555050565b600080549050905600a165627a7a72305820bdd0549ef41e9c70cc944a6c19e54da47ecda63a1c5edfc7024125b5c49b4acb0029"
var abi = [{"constant":false,"inputs":[{"name":"x","type":"uint256"}],"name":"set","outputs":[],"payable":false,"stateMutability":"nonpayable","type":"function"},{"constant":true,"inputs":[],"name":"get","outputs":[{"name":"retVal","type":"uint256"}],"payable":false,"stateMutability":"view","type":"function"}]
var contract = eth.contract(abi) // Contractのオブジェクトを生成
var myContract = contract.new({ from: eth.accounts[0], data: bin}) // Contractオブジェクト情報を含んだトランザクションをEthereumネットワークに送信
```
4. 採掘者はこのトランザクションを受信し、このContractを登録したブロックの採掘を行う。その際にContractのアドレスが付加される。

## 他人がContractアカウントにアクセスする方法

- 必要な情報
    - Contractのadress
    - Contractのabi

1. Contractアカウントへアクセスするオブジェクトの生成
```typescript
eth.contract(ABI_DEF).at(ADDRESS);
```
# 