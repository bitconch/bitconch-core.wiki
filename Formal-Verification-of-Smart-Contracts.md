# Formal Verification of Smart Contracts

Short Paper

Karthikeyan Bhargavan1, Antoine Delignat-Lavaud2, Cédric Fournet2,

Anitha Gollamudi3, Georges Gonthier2, Nadim Kobeissi1, Natalia Kulatova1,

Aseem Rastogi2, Thomas Sibut-Pinote1, Nikhil Swamy2,

and Santiago Zanella-Béguelin2 1

Inria

{karthikeyan.bhargavan,nadim.kobeissi,natalia.kulatova,thomas.sibut-pinote}@inria.fr 2	3
	
Microsoft Research	{antdl,fournet,gonthier,aseemr,nswamy,santiago}@microsoft.com	

Harvard University agollamudi@g.harvard.edu

## ABSTRACT
Ethereum is a framework for cryptocurrencies which uses blockchain technology to provide an open global computing platform, called the Ethereum Virtual Machine (EVM). EVM executes bytecode on a simple stack machine. Programmers do not usually write EVM code; instead, they can program in a JavaScript-like language, called Solidity, that compiles to bytecode. Since the main purpose of EVM is to execute smart contracts that manage and transfer digital assets (called Ether), security is of paramount importance. However, writing secure smart contracts can be extremely difficult: due to the openness of Ethereum, both programs and pseudonymous users can call into the public methods of other programs, leading to potentially dangerous compositions of trusted and untrusted code. This risk was recently illustrated by an attack on TheDAO contract that exploited subtle details of the EVM semantics to transfer roughly $50M worth of Ether into the control of an attacker. In this paper, we outline a framework to analyze and verify both the runtime safety and the functional correctness of Ethereum contracts by translation to F?, a functional programming language aimed at program verification.

## 1.	INTRODUCTION
Blockchain technology, pioneered by Bitcoin [7], provides a globally-consistent append-only ledger that does not rely on a central trusted authority. In Bitcoin, this ledger records transactions of a virtual currency, which is created by a process called mining. In the proof-of-work mining scheme, each node of the network can earn the right to append the next block of transactions to the ledger by finding a formatted value (which includes all transactions to appear in the block) whose SHA256 hash matches some difficulty threshold. The system is designed to ensure that blocks are mined at a constant rate: when too many blocks are submitted too quickly, the difficulty increases, thus raising the computational cost of mining.

Ethereum similarly founds a virtual currency, called the Ether, on a blockchain based on proof-of-work. Ethereum’s ledger is significantly more general than Bitcoin’s: it stores Turing-complete programs, in the form of Ethereum Virtual Machine (EVM) bytecode, and it enables transactions as function calls into that code, with additional data in the form of arguments. Programmable contracts may also access non-volatile storage and log events, both recorded in the ledger. Figure 1 shows a high-level view of the workflow in the Ethereum network.

The initiator of a transaction pays a fee for its execution, measured in units of gas. The miner who manages to append a block including the transaction gets to claim the fee converted to Ether at a specified gas price. Some operations are more expensive than others: for instance, writing to the ledger or initiating a transaction is four orders of magnitude more expensive than an arithmetic operation on stack values. Therefore, Ethereum can be thought of as a distributed computing platform where anyone can run code (theirs and others) by paying for the associated gas charges.

The integrity of the system relies on the honesty of a majority of miners: a miner may try to cheat by not running the program, or running it incorrectly, but honest miners will reject the block and fork the chain. Since the longest chain is the one considered valid, (notably for paying fees and block rewards) each miner is incentivized not to cheat, and to check each other’s work. Still, integrity only ensures that contract code is executed correctly, as specified by the EVM semantics, not that the contract behaves as intended by its programmer, which is the focus in this paper.
Ethereum currently runs smart contracts that manage millions of dollars, making their security highly sensitive. For instance, a variant of a well-documented reentrancy attack was recently exploited in TheDAO [2], a contract that implements a decentralized autonomous venture capital fund, leading to the theft of more than $50M worth of Ether. Recovering the funds required a hard fork of the blockchain, contrary to the code is law premise of the system. Such attacks raise the question of whether similar bugs could be prevented by static analysis [6], before uploading contracts to Ethereum.
![](https://ai2-s2-public.s3.amazonaws.com/figures/2017-08-08/4b13d7d3abcd071619bd4834882fccda95bc7c98/2-Figure1-1.png)

Figure 1: Overview of workflow in the Ethereum network

![](https://ai2-s2-public.s3.amazonaws.com/figures/2017-08-08/4b13d7d3abcd071619bd4834882fccda95bc7c98/2-Figure2-1.png)

Figure 2: Outline of our verification architecture

In this paper, we outline a framework to analyze and formally verify Ethereum smart contracts using F? [9], a functional programming language aimed at program verification. Such contracts are generally written in Solidity [3], a JavaScript-like language, and compiled down to EVM bytecode. However, analyzing lower-level EVM code is also useful, inasmuch as the Solidity compiler may not be fully trusted, and malicious code may be crafted in bytecode instead of Solidity. While it is clearly favorable to obtain both Solidity source code and EVM bytecode for a given smart contract, we design our architecture with the assumption that the verifier may only have the bytecode. At the moment of this writing, only 396 out of 112,802 contracts have their source code available on http://etherscan.io.

Our smart contract verification architecture uses a twopronged approach, summarized in Figure 2. We develop a language-based approach for verifying smart contracts, and present two prototype tools based on shallow embeddings in F? (that is, contracts are translated to F? programs that call an F? runtime library for all Ethereum operations):

Solidity? compiles Solidity contracts to F? (Section 2). It allows us to verify, at the source level, functional correctness specifications (such as contract invariants) and safety with respect to runtime errors.

## 2.	FROM SOLIDITY TO F*

In the spirit of previous work on type-based analysis of JavaScript programs [8], we advocate an approach where the programmer can verify high-level goals of a contract by embedding it in F?. In this section, we present both a tool to translate Solidity to F? and a sample automated analysis of embedded F? contracts based on F? typechecking.

Solidity programs consist of a number of contract declarations. Once compiled to EVM, contracts are installed using a special kind of account-creating transaction, which allocates an address to the contract. Unlike Bitcoin, where an address is the hash of the public key of an account, Ethereum addresses can refer indistinguishably to a contract or a user public key. Similarly, there is no distinction between transactions and method calls: sending Ether to a contract will implicitly call the fallback function (the unnamed method of the Solidity contract).

In fact, compiled contracts in the blockchain consist of a single entry point that decides depending on the incoming transaction (treated as a received message msg) which method code to invoke. The methods of a Solidity contract have access to ambient global variables that contain information about the contract (such as the current balance of the contract in this.balance), the transaction used to invoke the contract’s method (such as the source address in msg.sender and the amount of Ether received in msg.value), or the block in which the invoking transaction is mined (such as the miner’s timestamp in block.timestamp).

![](https://ai2-s2-public.s3.amazonaws.com/figures/2017-08-08/4b13d7d3abcd071619bd4834882fccda95bc7c98/3-Figure3-1.png)

Figure 3: Syntax of the Solidity subset supported by Solidity

In this exploratory work, we consider a restricted subset of Solidity, specified in Figure 3. Notably, the fragment we consider does not include loops, but does support recursion. The three main types of declarations within a contract are type declarations, property declarations and methods. Type declarations consist of C-like structs and enums, and mappings (associative arrays implemented as hash tables). Although properties and methods are reminiscent of object oriented programming, it is somewhat a confusing analogy: contracts are“instantiated”by the account creating transaction; this will allocate the properties of the contract in the global storage and call the constructor (the method with the same name as the contract). Despite the C++/Java-like access modifiers, all properties of a contract are stored in the Ethereum ledger, and as such, the internal state of all contracts is completely public. Methods are compiled in EVM into a single function that runs when a transaction is sent to the contract’s address. This transaction handler matches the requested method signature with the list of non-internal methods, and calls the relevant one. When no match is found, a fallback handler is called.
### 2.1	Translation to F*

Our translation of Solidity to F? proceeds as follows:

1.	contracts are translated to F? modules;

2.	type declarations are translated to type declarations: enums become sums of nullary data constructors, structs become records, and mappings become F? maps;

3.	all contract properties are packaged together within astate record, where each property is an F? reference;

4.	contract methods are translated to F? functions;

5.	if statements that have a continuation are rewritten, depending on whether one branch ends in return or throw (moving the continuation in the other branch) or not (we then duplicate the continuation in each branch).

6.	assignments are translated as follows: we keep an environment of local, state, and ambient global variable names: local variable declarations and assignments are translated to let bindings; globals are replaced with library calls; state properties are replaced with update on the state type;

7.	built-in method calls (e.g. address.send()) are replaced by library calls.

Figure 4 shows an example Solidity contract and its F? translation. The only type annotation added by the translation is a Eth effect on the contract’s methods, explained in Section 2.2. The translated contract uses the Solidity library, which defines the mapping type (a reference to a map) and the associated functions update_map and lookup. This library also defines the base numeric type uint, for unsigned 256-bit integers, and arithmetic operators.

### 2.2	An effect for detecting vulnerable patterns
The example in Figure 4 illustrates two major pitfalls of Solidity programming. First, many contract writers fail to realize that send and its variants are not guaranteed to succeed (send returns a bool). This language feature is surprising for Solidity programmers because all other runtime errors (such as running out of gas or call stack overflows) trigger an exception. Such exceptions, including those triggered by throw, safely revert all transactions and all changes to the contract’s properties. This is not the case of send: the programmer needs to undo any side effects manually when it returns false, e.g. by writing if(!addr.send(x)) throw.

![](https://ai2-s2-public.s3.amazonaws.com/figures/2017-08-08/4b13d7d3abcd071619bd4834882fccda95bc7c98/4-Figure4-1.png)

Figure 4: A simple bank contract in Solidity translated to F?

The other pitfall illustrated in MyBank is reentrancy. Since transactions are also method calls, transferring funds to another contract (either using send, or calling directly the fallback method) is a transfer of program control. In fact, MyBank suffers from a behavior similar to the one that allowed to drain TheDAO. Consider the malicious contract below:


