# 准备工作

* 授权公钥A 

	```
	{"Pubkey":"0x049998999fcdba044bdd81a6d87de60f12d55c200bdd93b3c011d1ce4c916321439f432ea58eb79c4c4b3011231b57ec21fe086ae1bd67519cce2b85207d49270e"}
	```

* 授权公钥B 

	```
	{"Pubkey":"0x0479dff263e4af1ea7aced5a5944c8d1b7cadda1019c869a650df9433e32b4b6bebe98d2c41b1150559111ceec86830d45f69b508e531b53ae0e759d83bab770c9"}
	```

* 普通地址 

	```account unlock 0x3a0d55dd4a6791011313ec4add1aa2c5c9d8 notimeout```

# 操作
## Token合约abi

* CMD
	
	```load_contract_abi a7b296cdf2c3164a13191014bf9551ea655a```

	这个demo最终是触发一个转账的多签交易.

## Authorization合约abi  

* CMD
	
	```load_contract_abi 0x99496b786bb418c4211a1ff7535b2d9d81a3```

## 创建多签账户 

* CMD 

	```create_msig_account <address> <executing_threshold> <proposer_threshold> <pubkey_weight> <pubkey_weight>```

	```<address>``` 发起创建的普通地址

	```<executing_threshold>``` 用生成的多签账户触发执行提案的权限threshold（同意该提案的公钥的权限总和的下限）

	```<proposer_threshold>``` 发起提案提案权限（发起提案人的公钥的权限下限）

	```<pubkey_weight>``` 至少1个授权公钥(如授权公钥A, 授权公钥B)，并附带权限(weight）

* 交易结果
 
 	```<msig_address>```

* Demo
	
	```
	create_msig_account 0x3a0d55dd4a6791011313ec4add1aa2c5c9d8 2 0 {"Pubkey":"0x049998999fcdba044bdd81a6d87de60f12d55c200bdd93b3c011d1ce4c916321439f432ea58eb79c4c4b3011231b57ec21fe086ae1bd67519cce2b85207d49270e","Weight":"1"} {"Pubkey":"0x0479dff263e4af1ea7aced5a5944c8d1b7cadda1019c869a650df9433e32b4b6bebe98d2c41b1150559111ceec86830d45f69b508e531b53ae0e759d83bab770c9","Weight":"1"}
	```

## unlock 授权公钥

* CMD 

	可假设其他人的操作

	```account unlock 0xec21fe086ae1bd67519cce2b85207d49270e notimeout```
	
	```account unlock 0x0d45f69b508e531b53ae0e759d83bab770c9 notimeout```

## 发起提案, 

* CMD 

	```propose <address> <msig_address> <name> <time> <packed_txn>```

	```<address>``` 发起提案的账户

	```<msig_address>``` 多签账户地址

	```<name>``` 提案名称（自定义）

	```<time>``` 超时时间（秒）

	```<packed_txn>``` packed txn (from是多签账户地址)

* 交易结果

	```<proposal_id>```

* Demo

	```
	propose 0x3a0d55dd4a6791011313ec4add1aa2c5c9d8 100222450a41049998999fcdba044bdd81a6 InitializeToken 60 {"from":"100222450a41049998999fcdba044bdd81a6","to":"99496b786bb418c4211a1ff7535b2d9d81a3","method":"Initialize","params":["aelf","AElf","100000","1"]}
	```

## 查看提案

* CMD 

	```check_proposal <proposal_id>```

## 通过提案

* CMD 

	```approve_proposal <address> <proposal_id>```

	
	```<address>``` (授权公钥的地址才有效)

## 执行提案

* CMD 

	```release_proposal <address> <proposal_id>```

