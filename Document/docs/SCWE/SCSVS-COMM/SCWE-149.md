---
title: 資金を受け取ることができないアドレスへの送金 (Transfers to Addresses That Cannot Receive Funds)
id: SCWE-149
alias: lack-of-recipient-validation
platform: []
profiles: [L1]
mappings:
  scsvs-cg: [SCSVS-COMM]
  scsvs-scg: [SCSVS-COMM-2]
  cwe: [755]
status: new
---

## 関連
- CWE-755: Improper Handling of Exceptional Conditions  
  [https://cwe.mitre.org/data/definitions/755.html](https://cwe.mitre.org/data/definitions/755.html)

## 説明
ETH やトークンを、それを受け取ることができないアドレス (例: `receive`/`fallback` を持たないコントラクト、受け取り時にリバートするもの) に送信すると、送金に失敗します。プッシュ型の配布 (例: エアドロップ、報酬の支払い) で、受取人の一人でも受け取ることができない場合、トランザクション全体がリバートし、すべての受取人に対するサービス拒否につながります。プル型のパターンでは、ユーザーが個別に受け取ることにより、これを回避します。

## 対策
- Prefer pull-based over push-based distributions.
- If push-based is required, use `try/catch` to skip failing recipients and track failures, or validate recipients (e.g., reject contracts that don't implement a receiver interface).

## 事例

### 脆弱
```solidity
pragma solidity ^0.8.0;

contract RewardDistributor {
    function distribute(address[] calldata users, uint256[] calldata amounts) external {
        for (uint256 i = 0; i < users.length; i++) {
            (bool ok, ) = users[i].call{value: amounts[i]}("");
            require(ok, "Transfer failed");  // One failure reverts entire batch
        }
    }
}
```

### 修正済み (プルベース)
```solidity
mapping(address => uint256) public pendingRewards;

function claim() external {
    uint256 amount = pendingRewards[msg.sender];
    require(amount > 0, "Nothing to claim");
    pendingRewards[msg.sender] = 0;
    (bool ok, ) = msg.sender.call{value: amount}("");
    require(ok, "Transfer failed");
}
```
