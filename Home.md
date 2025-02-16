## Index
- [Gas optimizations](#gas-optimizations)
- [Non-Critical issues](#non-critical-issues)
- [Low issues](#low-issues)
- [Medium severity issues](#medium-severity-issues)
- [High severity issues](#high-severity-issues)


## Gas optimizations

### <ins>Using bools for storage incurs overhead</ins>

Use uint256 for true/false to avoid a Gwarmaccess (100 gas), and to avoid Gsset (20000 gas) when changing from ‘false’ to ‘true’, after having been ‘true’ in the past. This can save 17100 gas per instance. 

**Reference**: 
- [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/58f635312aa21f947cae5f8578638a85aa2519f5/contracts/security/ReentrancyGuard.sol#L23-L27)

### <ins>Array length not cached outside of loop</ins>

Caching the length eliminates the additional `DUP<N>` required to store the stack offset and converts each of them to a `DUP<N>`. Gas saved: 3 per instance. 

**Reference**: 
- [[G‑14] `<array>`.length should not be looked up in every loop of a for-loop](https://code4rena.com/reports/2022-12-backed/#g14--arraylength-should-not-be-looked-up-in-every-loop-of-a-for-loop)

### <ins>Variables initialized with default value</ins>

When a variable is not set / initialized, it's assumed to have the default value. This means that explicitly initialize a variable with its default value wastes gas. 

**Reference**: 
- [Solidity tips and tricks to save gas and reduce bytecode size](https://mudit.blog/solidity-tips-and-tricks-to-save-gas-and-reduce-bytecode-size/)

### <ins>Missing implementation Shift Right/Left for division and multiplication</ins>

The `SHR` opcode only utilizes 3 gas, compared to the 5 gas used by the `DIV` opcode. Additionally, shifting is used to get around Solidity's division operation's division-by-0 prohibition. 

**Reference**: 
- [EVM Opcodes](https://www.evm.codes/)

### <ins>Unsigned integer comparison with `> 0`</ins>

Comparisons done using `!= 0` are cheaper than `> 0` when dealing with unsigned integer types. 

**Reference**: 
- [A Collection of Gas Optimisation Tricks - #7 by pcaversaccio](https://forum.openzeppelin.com/t/a-collection-of-gas-optimisation-tricks/19966/7)

### <ins>Long `revert`/`require` string</ins>

Strings in `require()` / `revert()` longer than 32 bytes cost extra gas. 

**Reference**: 
- [require() revert() Strings Longer Than 32 Bytes Cost Extra Gas](https://code4rena.com/reports/2022-12-caviar#g-03-requirerevert-strings-longer-than-32-bytes-cost-extra-gas)

### <ins>Postfix increment/decrement used</ins>

The prefix increment / decrease expression returns the updated value after it's incremented while the postfix increment / decrease expression returns the original value. Be careful when employing this optimization anytime the return value of the expression is utilized later; for instance, `uint a = i++` and `uint a = ++i` produce different values for `a`. 

**References**: 
- [Why does ++i cost less gas than i++?](https://ethereum.stackexchange.com/questions/133161/why-does-i-cost-less-gas-than-i#answer-133164)
- [Gas Optimizations for the Rest of Us](https://m1guelpf.blog/d0gBiaUn48Odg8G2rhs3xLIjaL8MfrWReFkjg8TmDoM)

### <ins>Variable not constant/immutable</ins>

If a variable doesn't need to change, use `constant` or `immutable`. This will avoid the fees due to a `SLOAD` operation. 

**Reference**: 
- [Solidity Gas Optimizations pt.2 - Constants](https://dev.to/javier123454321/solidity-gas-optimizations-pt-2-constants-570d)

### <ins>Make function external instead of public</ins>

Version `0.6.9` removed the restriction on public functions accepting calldata arguments. Public functions for Solidity versions `0.6.9` have to transfer the parameters to memory. 

**Reference**: 
- [Public vs External Functions in Solidity | Gustavo (Gus) Guimaraes post](https://gus-tavo-guim.medium.com/public-vs-external-functions-in-solidity-b46bcf0ba3ac)
- [StackOverflow answer](https://ethereum.stackexchange.com/questions/19380/external-vs-public-best-practices?answertab=active#tab-top)

### <ins>Mark payable functions guaranteed to revert when called by normal users</ins>

If a normal user tries to pay the function and a function modifier, such as onlyOwner, is applied, the function will revert. By making the function payable, valid callers will avoid paying for gas as the compiler won't verify that a payment was made. The extra opcodes avoided are `CALLVALUE(2)`, `DUP1(3)`, `ISZERO(3)`, `PUSH2(3)`, `JUMPI(10)`, `PUSH1(3)`, `DUP1(3)`, `REVERT(0)`, `JUMPDEST(1)`, `POP(2)` which costs an average of about 21 gas per call to the function, in addition to the extra deployment cost. 

**Reference**: 
- [[G‑11] Functions guaranteed to revert when called by normal users can be marked](https://code4rena.com/reports/2022-12-backed/#g11--functions-guaranteed-to-revert-when-called-by-normal-users-can-be-marked-payable)

### <ins>Use assembly to check for `address(0)`</ins>

By checking for `address(0)` using assembly language, you can avoid the use of more gas-expensive operations such as calling a smart contract or reading from storage. This can save 6 gas per instance. 

**Reference**: 
- [Solidity Assembly: Checking if an Address is 0 (Efficiently)](https://medium.com/@kalexotsu/solidity-assembly-checking-if-an-address-is-0-efficiently-d2bfe071331)

### <ins>Use `require` instead of `assert` when possible</ins>

If `assert()` returns a false assertion, it compiles to the invalid opcode `0xfe`, which eats up all the gas left and completely undoes the changes. `require()` compiles to `0xfd`, which is the opcode for a `REVERT`, indicating that it will return the remaining gas if it returns a false assertion. 

**Reference**: 
- [Assert() vs Require() in Solidity – Key Difference & What to Use](https://codedamn.com/news/solidity/assert-vs-require-in-solidity)

### <ins>Usage of uints/ints smaller than 32 bytes (256 bits) incurs overhead</ins>

Gas consumption can be greater if you use items that are less than 32 bytes in size. This is such that the EVM can only handle 32 bytes at once. In order to increase the element's size from 32 bytes to the necessary amount, the EVM must do extra operations if it is lower than that. When necessary, it is advised to utilize a bigger size and then downcast. 

**References**: 
- [Layout of State Variables in Storage | Solidity docs](https://docs.soliditylang.org/en/v0.8.11/internals/layout_in_storage.html#layout-of-state-variables-in-storage)
- [GAS OPTIMIZATIONS ISSUES by Gokberk Gulgun](https://hackmd.io/@W1m6lTsFT5WAy9C_lRTX_g/rkr5Laoys)

### <ins>Use `selfbalance()` instead of `address(this).balance`</ins>

The `BALANCE` opcode costs 100 GAS minimum, `SELFBALANCE` costs 5 GAS minimum. 

**References**: 
- [BALANCE | EVM Codes](https://www.evm.codes/#31?fork=merge)
- [SELFBALANCE | EVM Codes](https://www.evm.codes/#47?fork=merge)

### <ins>Usage of constant keccak variables results in extra hashing</ins>

The usage of `constant` for keccak variables results in extra hashing and more gas. You should use `immutable`. This saves about 20 gas. 

**References**: 
- [Change Constant to Immutable for keccak Variables | Solidity Gas Optimizations Tricks | by Vladislav Yaroshuk | Better Programming](https://betterprogramming.pub/solidity-gas-optimizations-and-tricks-2bcee0f9f1f2#1e4c), 
- [ethereum/solidity#9232 (comment)](https://github.com/ethereum/solidity/issues/9232#issuecomment-646131646)
- [Inefficient Hash Constants](https://github.com/seen-haus/seen-contracts/issues/29)

### <ins>Split `require()` statements that use `&&` to save gas</ins>

To save gas, it is advised to use two `require` instead of using one `require` with the operator `&&`. This can save 8 gas per instance. 

**Reference**: 
- [How to Write Gas Efficient Contracts in Solidity – Yos Riady](https://yos.io/2021/05/17/gas-efficient-solidity/#tip-11-splitting-require-statements-that-use--saves-gas)

### <ins>`x += y` costs more gas than `x = x + y` for state variables</ins>

Gas can be saved by substituting the addition operator with plus-equals, same for minus. This can save 10 gas per instance. 

**Reference**: 
- [StateVarPlusEqVsEqPlus.md](https://gist.github.com/IllIllI000/cbbfb267425b898e5be734d4008d4fe8)

### <ins>`++i/i++` should be `unchecked{++i}`/`unchecked{i++}` when it is not possible for them to overflow</ins>

In solidity versions `0.8.0` and higher, unchecked saves 30-40 gas per loop. 

**Reference**: 
- [[G-02] ++i/i++ Should Be unchecked{++i}/unchecked{i++} When It Is Not Possible For Them To Overflow, As Is The Case When Used In For- And While-loops](https://code4rena.com/reports/2022-12-caviar/#g-02-ii-should-be-uncheckediuncheckedi-when-it-is-not-possible-for-them-to-overflow-as-is-the-case-when-used-in-for--and-while-loops)

### <ins>Superfluos event fields</ins>

In the event information, `block.number` and `block.timestamp` are already added by default. 

**Reference**: 
- [[G-08] Superfluous event fields](https://code4rena.com/reports/2022-12-caviar/#g-08-superfluous-event-fields)

### <ins>Use `if(x)` or `if(!x)` instead of `if (x == bool)`</ins>

Avoid comparing boolean expressions to boolean literals. This will reduce complexity and gas. 

**Reference**: 
- [Don't compare boolean expressions to boolean literals | AuditBase](https://detectors.auditbase.com/boolean-literal-gas-optimization)

### <ins>When possible, use non-strict comparison `>=` and/or `=<` instead of `>` `<`</ins>

Non-strict inequalities are cheaper than strict ones due to some supplementary checks (`ISZERO`, 3 gas). It will save 15–20 gas. 

**Reference**: 
- [Solidity Gas Optimizations Tricks](https://betterprogramming.pub/solidity-gas-optimizations-and-tricks-2bcee0f9f1f2)

### <ins>If possible, use private rather than public for constants</ins>

If necessary, the values can be obtained from the verified contract source code; alternatively, if there are many values, a single getter function that returns a tuple containing the values of all currently-public constants can be used. The compiler doesn't have to write non-payable getter functions for deployment calldata, store the value's bytes somewhere other than where it will be used, or add another entry to the method ID table. This saves 3406-3606 gas in deployment gas. 

**Reference**: 
- [[G‑16] Using private rather than public for constants, saves gas](https://code4rena.com/reports/2022-12-backed/#g16--using-private-rather-than-public-for-constants-saves-gas)


### <ins>Use a more recent version of Solidity to save gas</ins>

Use a version of Solidity at least `0.8.10` to have external calls skip contract existence checks if the external call has a return value (from v `0.8.10`), get custom errors, which are cheaper at deployment than `revert()`/`require()` strings (from v `0.8.4`), get better struct packing and cheaper multiple storage reads (from v `0.8.3`) and get simple compiler automatic inlining (from v `0.8.2`). 

**Reference**: 
- [[G-06] Use a more recent version of Solidity](https://code4rena.com/reports/2022-12-backed/#g06--use-a-more-recent-version-of-solidity)


## Non-Critical issues

### <ins>`require()`/`revert()` statements should have descriptive reason strings</ins>

To increase overall code clarity and aid in debugging whenever a need is not met, think about adding precise, informative error messages to all `require` and `revert` statements. 

**References**: 
- [Error handling: Assert, Require, Revert and Exceptions](https://docs.soliditylang.org/en/v0.8.17/control-structures.html#error-handling-assert-require-revert-and-exceptions)
- [Missing error messages in require statements | Opyn Bull Strategy Contracts Audit](https://blog.openzeppelin.com/opyn-bull-strategy-contracts-audit/#missing-error-messages-in-require-statements)

### <ins>Unnamed return parameters</ins>

To increase explicitness and readability, take into account introducing and utilizing named return parameters. 

**Reference**: 
- [Unnamed return parameters | Opyn Bull Strategy Contracts Audit](https://blog.openzeppelin.com/opyn-bull-strategy-contracts-audit/#unnamed-return-parameters)

### <ins>Usage of `abi.encodePacked` instead of `bytes.concat()` for Solidity version `>= 0.8.4`</ins>

From the Solidity version `0.8.4` it was added the possibility to use `bytes.concat` with variable number of `bytes` and `bytesNN` arguments. With a more evocative name, it functions as a restricted `abi.encodePacked`.

**References**: 
- [Solidity 0.8.4 Release Announcement](https://blog.soliditylang.org/2021/04/21/solidity-0.8.4-release-announcement/)
- [Remove abi.encodePacked #11593](https://github.com/ethereum/solidity/issues/11593)

### <ins>For modern and more readable code; update import usages</ins>

To be sure to only import what you need, use specific imports using curly brackets. 

**Reference**: 
- [[N-03] For modern and more readable code; update import usages | PoolTogether contest](https://code4rena.com/reports/2022-12-pooltogether#n-03-for-modern-and-more-readable-code-update-import-usages)

### <ins>Code base comments with TODOs</ins>

Consider keeping track of all TODO comments in the backlog of issues and connecting each inline TODO to the related item. Before deploying to a production environment, all TODOs must be completed. 

**Reference**: 
- [TODO comments in the code base | zkSync Layer 1 Audit](https://blog.openzeppelin.com/zksync-layer-1-audit/#todo-comments-in-the-code-base)

### <ins>`SPDX-License-Identifier` missing</ins>

Missing license agreements (`SPDX-License-Identifier`) may result in lawsuits and improper forms of use of code. 

**Reference**: 
- [Missing license identifier | UMA DVM 2.0 Audit](https://blog.openzeppelin.com/uma-dvm-2-0-audit/#missing-license-identifier)

### <ins>File is missing pragma</ins>

Without a pragma statement, the smart contract may encounter compatibility issues with future compiler versions, leading to unpredictable behavior. 

**Reference**: 
- [[N‑08] File is missing version pragma | ENS Contest Code4rena](https://code4rena.com/reports/2022-07-ens#n08-file-is-missing-version-pragma)

### <ins>Consider commenting why the body of the function is empty</ins>

The functions shown have an empty body. Consider commenting why for a clearer reading of the code. 

**Reference**: 
- [[N-12] Empty blocks should be removed or Emit something](https://code4rena.com/reports/2022-11-non-fungible/#n-12-empty-blocks-should-be-removed-or-emit-something)

### <ins>Magic Numbers in contract</ins>

Magic numbers, undefined numeric literals embedded directly into the code, pose a risk to the readability, maintainability, and security of Solidity smart contracts. To mitigate this issue, establish clear constants or variables for numeric values, providing meaningful context and promoting code transparency. 

**Reference**: 
- [Magic numbers are used | Forta Protocol Audit](https://blog.openzeppelin.com/forta-protocol-audit#magic-numbers-are-used)

### <ins>`public` function not used internally could be marked as `external`</ins>

`public` functions in a smart contract that aren't actually used within the contract itself could be marked as `external` as they serve no purpose internally.


## Low issues

### <ins>Compiler version Pragma is non-specific</ins>

For non-library contracts, floating pragmas may be a security risk for application implementations, since a known vulnerable compiler version may accidentally be selected or security tools might fallback to an older compiler version ending up checking a different EVM compilation that is ultimately deployed on the blockchain. 

**References**: 
- [Version Pragma | Solidity documents](https://docs.soliditylang.org/en/latest/layout-of-source-files.html#version-pragma)
- [4.6 Unspecific compiler version pragma | Consensys Audit of 1inch Liquidity Protocol](https://consensys.net/diligence/audits/2020/12/1inch-liquidity-protocol/#unspecific-compiler-version-pragma)

### <ins>Unsafe ERC20 operations</ins>

ERC20 operations might not be secure due to multiple implementations and vulnerabilities in the standard. It is advised to use OpenZeppelin's SafeERC20 or, at least, wrap each operation in a `require` statement. 

**References**: 
- [L001 - Unsafe ERC20 Operation(s)](https://github.com/byterocket/c4-common-issues/blob/main/2-Low-Risk.md#l001---unsafe-erc20-operations)
- [ERC20 OpenZeppelin documentation, contracts/IERC20.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC20/IERC20.sol#L43)

### <ins>Deprecated OpenZeppelin library functions</ins>

The contracts use deprecated OpenZeppelin Library functions, it is recommend that you avoid using them. 

**References**: 
- [openzeppelin-contracts/issues/1064](https://github.com/OpenZeppelin/openzeppelin-contracts/issues/1064)
- [[L-1] Do not use deprecated library functions](https://gist.github.com/Picodes/ab2df52379e4b4993709be1b91aab651#l-1-do-not-use-deprecated-library-functions)

### <ins>Avoid using `abi.encodePacked()` with dynamic types when passing the result to a hash function</ins>

Instead of using `abi.encodePacked()` use `abi.encode()`. It will pad items to 32 bytes, which will prevent [hash collisions](https://docs.soliditylang.org/en/v0.8.13/abi-spec.html#non-standard-packed-mode). It is possible to cast to `bytes()` or `bytes32()` in place of `abi.encodePacked()` when there is just one parameter, see [how to compare strings in solidity?](https://ethereum.stackexchange.com/questions/30912/how-to-compare-strings-in-solidity#answer-82739). `bytes.concat()` should be used if all parameters are strings or bytes. 

**Reference**: 
- [[L-1] abi.encodePacked() should not be used with dynamic types when passing the result to a hash function such as keccak256()](https://gist.github.com/GalloDaSballo/39b929e8bd48704b9d35b448aaa29480#l-1--abiencodepacked-should-not-be-used-with-dynamic-types-when-passing-the-result-to-a-hash-function-such-as-keccak256)

### <ins>Use `safeTransferOwnership` instead of the `transferOwnership` method</ins>

`transferOwnership` function is used to change ownership. It is reccomended to use a 2 structure `transferOwnership` which is safer, such as `safeTransferOwnership`. 

**Reference**: 
- [[L-02] Use safeTransferOwnership instead of transferOwnership function | Caviar contest](https://code4rena.com/reports/2022-12-caviar/#l-02-use-safetransferownership-instead-of-transferownership-function)

### <ins>Draft OpenZeppelin dependencies</ins>

OpenZeppelin draft contracts may not have undergone sufficient security auditing or are subject to change as a result of upcoming development. 

**Reference**: 
- [[L-02] Draft OpenZeppelin Dependencies | prePO contest](https://code4rena.com/reports/2022-12-prepo/#l-02-draft-openzeppelin-dependencies)

### <ins>Timestamp dependency: use of `block.timestamp` (or `now`)</ins>

The timestamp of a block is provided by the miner who mined the block. As a result, the timestamp is not guaranteed to be accurate or to be the same across different nodes in the network. In particular, an attacker can potentially mine a block with a timestamp that is favorable to them, known as \selective packing\. For example, an attacker could mine a block with a timestamp that is slightly in the future, allowing them to bypass a time-based restriction in a smart contract that relies on `block.timestamp`. This could potentially allow the attacker to execute a malicious action that would otherwise be blocked by the restriction. It is reccomended to, instead, use an alternative timestamp source, such as an oracle, that is not susceptible to manipulation by a miner. 

**References**: 
- [Timestamp dependence | Solidity Best Practices for Smart Contract Security](https://consensys.net/blog/developers/solidity-best-practices-for-smart-contract-security/)
- [What Is Timestamp Dependence?](https://halborn.com/what-is-timestamp-dependence/)

### <ins>Usage of calls inside of loop</ins>

A denial-of-service attack might result from calls made inside a loop. 

**Reference**: 
- [Calls inside a loop | Slither](https://github.com/crytic/slither/wiki/Detector-Documentation#calls-inside-a-loop)

### <ins>Outdated Compiler Version</ins>

Using an older compiler version might be risky, especially if the version in question has faults and problems that have been made public. 

**References**: 
- [SWC-102](https://swcregistry.io/docs/SWC-102)
- [Etherscan Solidity Bug Info](https://etherscan.io/solcbuginfo)

### <ins>Use `Ownable2StepUpgradeable` instead of `OwnableUpgradeable` contract</ins>

It is recommended to use [Ownable2StepUpgradeable](https://github.com/OpenZeppelin/openzeppelin-contracts-upgradeable/blob/master/contracts/access/Ownable2StepUpgradeable.sol) instead of OwnableUpgradeable contract. 

**Reference**: 
- [[L-04] Use Ownable2StepUpgradeable instead of OwnableUpgradeable contract](https://code4rena.com/reports/2022-11-redactedcartel/#l-04-use-ownable2stepupgradeable-instead-of-ownableupgradeable-contract)

### <ins>`ecrecover()` does not check for `address(0)`</ins>

In the contract it was found the use of `ecrecover()` without implementing proper checks for `address(0)`. When a signature is incorrect, ecrecover may occasionally provide a random address rather than 0. It is also reccomended to implement the OpenZeppelin solution [ECDSA.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/cryptography/ECDSA.sol). 

**Reference**: 
- [What is ecrecover in Solidity?](https://soliditydeveloper.com/ecrecover)

### <ins>Use `require` instead of `assert`</ins>

It is reccomended to use `require` instead of `assert` since the latest, when false, uses up all the remaining gas and reverts all the changes made. 

**Reference**: 
- [Require vs Assert in Solidity](https://dev.to/tawseef/require-vs-assert-in-solidity-5e9d)

### <ins>Deprecated ChainLink library function</ins>

[As per Chainlink's documentation](https://docs.chain.link/data-feeds/api-reference), the contracts use deprecated ChainLink Library functions, it is recommend that you avoid using them.

### <ins>Solidity >= 0.8.20 `PUSH0` opcode incompatibility across EVM chains</ins>

Solidity compiler version 0.8.20 introduces a bytecode optimization that utilizes PUSH0 opcodes for gas efficiency. However, this may cause deployment issues on EVM implementations, such as certain L2 chains, that do not support PUSH0. It's crucial to consider the target deployment chain's compatibility and select the appropriate Solidity version or adjust the compiler settings to ensure seamless contract deployment.

### <ins>Declared and not used errors in the contract</ins>

Some errors are declared in the contract but are never used. It is advisable to examine them to ascertain whether they need to be used or possibly comment or delete them.

## Medium severity issues

### <ins>Centralization risk detected: contract has a single point of control</ins>

Centralization risks are weaknesses that malevolent project creators as well as hostile outside attackers can take advantage of. They may be used in several forms of attacks, including rug pulls. When contracts have a single point of control, contract owners need to be trusted to prevent fraudulent upgrades and money draining since they have privileged access to carry out administrative chores. Some solutions to this issue include implementing timelocks and/or multi signature custody. 

**Reference**: 
- [Trusting a Smart Contract Means Trusting Its Owners: Understanding Centralization Risk](https://arxiv.org/html/2312.06510v1)
- [UK Court Ordered Oasis to Exploit Own Security Flaw to Recover 120k wETH Stolen in Wormhole Hack](https://medium.com/@observer1/uk-court-ordered-oasis-to-exploit-own-security-flaw-to-recover-120k-weth-stolen-in-wormhole-hack-fcadc439ca9d)

### <ins>Use `_safeMint` instead of `_mint`</ins>

In favor of `_safeMint()`, which guarantees that the receiver is either an EOA or implements IERC721Receiver, `_mint()` is deprecated. 

**References**: 
- [OpenZeppelin warning ERC721.sol#L271](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/d4d8d2ed9798cc3383912a23b5e8d5cb602f7d4b/contracts/token/ERC721/ERC721.sol#L271)
- [solmate _safeMint](https://github.com/transmissions11/solmate/blob/4eaf6b68202e36f67cab379768ac6be304c8ebde/src/tokens/ERC721.sol#L180)
- [OpenZeppelin _safeMint](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/d4d8d2ed9798cc3383912a23b5e8d5cb602f7d4b/contracts/token/ERC721/ERC721.sol#L238-L250)

### <ins>NFT can be frozen in the contract, use `_safeMint` instead of `_mint`</ins>

The NFT can be frozen in the contract if `msg.sender` is an address for a contract that does not support ERC721. This means that users could lose their NFT. It is reccomended to use `_safeMint` instead of `_mint`. 

**References**: 
- [EIP-721](https://eips.ethereum.org/EIPS/eip-721)
- [ERC721.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC721/ERC721.sol#L274-L285)

### <ins>Use of the deprecated `latestAnswer` function in contracts</ins>

[As per Chainlink's documentation](https://docs.chain.link/data-feeds/api-reference#latestanswer), the `latestAnswer` function is no longer recommended for use. This function does not generate an error in case no answer is available; instead, it returns 0, which could lead to inaccurate prices being provided to various price feeds or potentially result in a Denial of Service. It is recommended to use [`latestRoundData()`](https://docs.chain.link/data-feeds/api-reference#latestrounddata).

### <ins>SafeTransferLib.sol does not check if a token is a contract or not</ins>

[As per Solmate's SafeTransferLib.sol](https://github.com/transmissions11/solmate/blob/main/src/utils/SafeTransferLib.sol#L9), the contract does not verify the existence of the token contract, delegating this responability to the caller. This creates the possiblity for a honeypot attack. An example is the [Qubit Finance hack in January 2022](https://www.halborn.com/blog/post/explained-the-qubit-hack-january-2022). Consider using [OpenZeppelin's SafeERC20](https://docs.openzeppelin.com/contracts/2.x/api/token/erc20#SafeERC20) instead.


### <ins>Nested loops could lead to Denial of Service</ins>

Nested loops in Solidity can lead to an exponential increase in gas consumption. This can cause transactions to fail causing a Denial of Service which can compromise the reliability and scalability of the protocol.


### <ins>The output of the `ECDSA.recover` function is not checked</ins>

The `ECDSA.recover` function [returns `address(0)`](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v2.5.1/contracts/cryptography/ECDSA.sol#L28) if the signature provided is invalid and this can result in unintended behavior. Consider check the output and reverting if it is `address(0)`

### <ins>The result of the `transfer` or `transferFrom` function is not checked</ins>

Implementations of ERC20 are not always consistent. On failure, some `transfer` and `transferFrom` implementations might return `false` rather than reverting. To prevent these errors, it is advisable to encapsulate such calls in `require()` instructions.

### <ins>Use of `block.number` could lead to different results across EVM chains</ins>

Using `block.number` in Solidity can cause issues on Layer 2 networks like Optimism and Arbitrum due to differences in how block numbers are interpreted. On Optimism, `block.number` reflects the L2 block number, while on Arbitrum, it represents the L1 block number. These discrepancies can lead to logic errors in contracts relying on `block.number` for time-sensitive operations or calculations, making it unsuitable for cross-chain deployments.

### <ins>Stale Oracle Data Validation Missing in Contract Logic</ins>

The contract fetches price or data values from Oracles (e.g., Chainlink) without validating the freshness of the returned data. Oracles typically provide a timestamp (`latestTimestamp`) along with the price or data value, which indicates when the data was last updated. If the Oracles are down, unresponsive, or delayed, outdated data may be fetched and used in contract operations, potentially leading to incorrect calculations or vulnerabilities. It is advised to implement a check to ensure that the data is recent and within an acceptable staleness threshold (e.g., 1 hour).

References:
- [Cyfrin CodeHawks | Ignite](https://codehawks.cyfrin.io/c/2025-01-benqi) (previous report)
- [Chainlink's latestRoundData return stale or incorrect result](https://github.com/sherlock-audit/2023-05-ironbank-judging/blob/main//001-M/344.md)



## High severity issues

### <ins>Use of `delegatecall` inside of a loop</ins>

Using `delegatecall` in a payable function within a loop can pose a vulnerability where each call retains the `msg.value` of the initial transaction. This can lead to unexpected behaviors, especially in scenarios involving fund transfers. 

**References**: 
- ["Two Rights Might Make A Wrong" by samczsun](https://www.paradigm.xyz/2021/08/two-rights-might-make-a-wrong)

### <ins>Arbitrary `from` in `transferFrom` / `safeTransferFrom`</ins>

Allowing any `from` address to be passed to `transferFrom` (or `safeTransferFrom`) may result in potential loss of funds, as it enables anyone to transfer tokens from the designated address upon approval.

### <ins>Outdated version of openzeppelin-contracts</ins>

Implementing an outdated version of `@openzeppelin/contracts`, specifically prior to version 4.9.5, introduces multiple high severity issues into the protocol's smart contracts, posing significant security risks. Immediate updating is crucial to mitigate vulnerabilities and uphold the integrity and trustworthiness of the protocol's operations. [Check openzeppelin-contracts public reported and fixed security issues](https://github.com/OpenZeppelin/openzeppelin-contracts/security).

### <ins>Outdated version of openzeppelin-contracts-upgradeable</ins>

Implementing an outdated version of `@openzeppelin/contracts-upgradeable`, specifically prior to version 4.9.5, introduces multiple high severity issues into the protocol's smart contracts, posing significant security risks. Immediate updating is crucial to mitigate vulnerabilities and uphold the integrity and trustworthiness of the protocol's operations. [Check openzeppelin-contracts public reported and fixed security issues](https://github.com/OpenZeppelin/openzeppelin-contracts-upgradeable/security).

### <ins>Use of `msg.value` inside of a loop</ins>

Using `msg.value` inside a loop can be problematic as the same value will be reused and this can lead to breaking protocol logic depending on the scenario.