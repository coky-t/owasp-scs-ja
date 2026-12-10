---
title: ガバナンス実行での定足数バリデーションの欠如 (Missing Quorum Validation in Governance Execution)
id: SCWE-100
alias: missing-governance-quorum-validation
platform: []
profiles: [L1]
mappings:
  scsvs-cg: [SCSVS-GOV]
  scsvs-scg: [SCSVS-GOV-3]
  cwe: [754]
status: new
---

## 関連
- CWE-754: Improper Check for Unusual or Exceptional Conditions  
  [https://cwe.mitre.org/data/definitions/754.html](https://cwe.mitre.org/data/definitions/754.html)

## 説明
最低参加閾値 (クォーラム) を設けることなく、単に投票数 (例: 「賛成」が「反対」を上回る) のみに基づいて提案を実行できるガバナンスシステムでは、コミュニティの参加がごくわずかでも提案を実行できてしまいます。クォーラムがチェックされない場合、ごくわずかの投票でも提案が「可決」する可能性があり、大量のトークンを持つ小規模のグループや攻撃者が、コミュニティの正当な支持を欠く変更を押し通す恐れがあります。

## 対策
- 実行を許可する前に、最低限のクォーラム (例: 総供給量や投票権の割合) を設けます。
- 投票の過半数とクォーラムの両方が満たされていることを要求します。クォーラムが満たされない場合は実行を取り消します。
- 最終ブロック操作を防ぐために、時間加重型や参加状況に基づくクォーラムを検討します。

## 事例

### 脆弱
```solidity
pragma solidity ^0.8.0;

contract VulnerableGov {
    mapping(uint256 => uint256) public forVotes;
    mapping(uint256 => uint256) public againstVotes;
    uint256 public totalSupply;

    function execute(uint256 proposalId) external {
        require(forVotes[proposalId] > againstVotes[proposalId], "proposal failed");
        // No quorum check — can execute with 2 for, 1 against even if totalSupply is 1M
        _executeProposal(proposalId);
    }
}
```

### 修正済み
```solidity
pragma solidity ^0.8.0;

contract SecureGov {
    mapping(uint256 => uint256) public forVotes;
    mapping(uint256 => uint256) public againstVotes;
    uint256 public totalSupply;
    uint256 public constant QUORUM_BPS = 400; // 4%

    function execute(uint256 proposalId) external {
        uint256 totalVotes = forVotes[proposalId] + againstVotes[proposalId];
        require(forVotes[proposalId] > againstVotes[proposalId], "proposal failed");
        require(totalVotes * 10000 >= totalSupply * QUORUM_BPS, "quorum not met");
        _executeProposal(proposalId);
    }
}
```
