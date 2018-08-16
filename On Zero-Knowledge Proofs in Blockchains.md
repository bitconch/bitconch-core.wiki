# On Zero-Knowledge Proofs in Blockchains
**Written by: Lukas Schor of The Argon Group**

![](https://cdn-images-1.medium.com/max/2000/1*GNlZGiQbh3nqcBur0cVTUQ.png)

Zero-knowledge proofs are generating excitement lately due to their potential to increase privacy and security in blockchain applications. The concept itself is not new, as cryptographers have been working with zero-knowledge proofs for years, but the technique is only just now poised to redefine the concept of online privacy. In this piece we are explaining the basic principles of zero-knowledge proofs and how they can be applied in the context of blockchains.

Make sure to <u>[follow us on Twitter](https://twitter.com/TheArgonGroup) </u>to get further insight about the cryptoasset market, ICO regulation and all initiatives of The Argon Group.

## What is zero-knowledge proof?
The notion of <u>[zero-knowledge](https://en.wikipedia.org/wiki/Zero-knowledge_proof)</u> was first proposed in 1985 by MIT researchers Shafi Goldwasser, Silvio Micali and Charles Rackoff in their paper <u>[“The knowledge complexity of interactive proof systems”](http://people.csail.mit.edu/silvio/Selected%20Scientific%20Papers/Proof%20Systems/The_Knowledge_Complexity_Of_Interactive_Proof_Systems.pdf)</u>:
```
A zero-knowledge protocol is a method by which one party (the prover) can prove to another party (the verifier) that something is true, without revealing any information apart from the fact that this specific statement is true.
```

In other words; zero-knowledge proofs let you validate the truth of something without revealing how you know that truth or sharing the content of this truth with the verifier. This principle is based on an algorithm that takes some data as input and returns either ‘true’ or ‘false’.

![](https://cdn-images-1.medium.com/max/1400/1*25Qdt_ysMwFghFXVWjqG3g.png)

There are three requirements that must be met by any zero-knowledge application:

- Completeness: If the input is true, the zero-knowledge proof always returns ‘true’
- Soundness: If the input is false, it is not possible to trick the zero-knowledge proof to return ‘true’
- Privacy: The input can not be obtained by any other party

## How does zero-knowledge proof work?
The best way to explain the process of zero-knowledge proofs is with a non-digital example which is, of course, far from the complexity of zero-knowledge proofs but very well explains how they work.

Let us assume there is a blind person and two balls, one black and one white. You then would like to prove to the blind person that these balls are indeed of differing colors without revealing the individual colors of each ball.

![](https://cdn-images-1.medium.com/max/800/0*Yuz2ekVt0GQZsQ-u.)

For this, you ask the blind person to hide both balls under the table and bring one ball back up for you to see. After that, he should hide the ball back under the table and then either show the same ball or the other one. As a result, you can prove to the blind person that the colors are different by saying whether he changed the balls under the table or not.

Obviously, the other person might think that you were just lucky and is not yet completely convinced that both balls have indeed different colors. Zero-knowledge proofs solve this problem by repeating the experiment over and over again. After every round, your chance of being consistently right by pure luck goes down by half. So with 5 rounds, you have a 1 in 32 chance of successfully faking. With 10 rounds, it is 1 in 1024, and with 20 rounds, it is about one in a million. This way one can reach any probabilistic level of proof that is desired, although an absolute certainty can never be achieved.

Actual zero-knowledge proofs do not deal with balls, of course, but proof the validity of any kind of data. This includes financial data (transactions) or personal data (passwords, names, etc.).
## What are zk-Snarks?
You might already have stumbled upon the term ‘zk-Snarks’. The term was<u> [introduced in 2012](https://dl.acm.org/citation.cfm?id=2090263 "introduced in 2012")</u> by Nir Bitansky, Ran Canetti, Alessandro Chiesa & Eran Tromer and describes a special variation of the zero-knowledge technique. zk-SNARKs introduce a number of innovations that render them usable in blockchains. Most importantly, zk-SNARKs reduce the size of the proofs and the computational effort required to verify them.

![](https://cdn-images-1.medium.com/max/800/1*MA94TOvqKskW3ep7UcQzEQ.png)

## Zero-knowledge proofs in blockchains

Zero-knowledge protocols enable the transfer of assets across a distributed, peer-to-peer blockchain network with complete privacy. In regular blockchain transactions, when an asset is sent from one party to another, the details of that transaction are visible to every other party in the network. By contrast, in a zero knowledge transaction, the others only know that a valid transaction has taken place, but nothing about the sender, recipient, asset class and quantity. The identity and amount being spent can remain hidden, and problems such as “<u>[front-running](http://hackingdistributed.com/2017/08/28/submarine-sends>[front-running](http://hackingdistributed.com/2017/08/28/submarine-sends/ "front-running")</u>” can be avoided.

The most prominent blockchain-based system using zero-knowledge proofs is ZCash, which was also the <u>[first cryptocurrency to implement zk-SNARKs](https://z.cash/technology/zksnarks.html "first cryptocurrency to implement zk-SNARKs")</u>. Other blockchain-based systems have since also <u>[ incorporate zero-knowledge proofs](https://www.coindesk.com/zk-snarks-everywhere-ethereum-privacy-tech-hits-tipping-point/ " incorporate zero-knowledge proofs")</u> into their solutions to allow for transactions to be verified while protecting user/transaction privacy. Probably the best known of which is Ethereum, which implemented zk-SNARKS as part of the <u>[Byzantium upgrade](https://cointelegraph.com/news/ethereum-upgrade-byzantium-is-live-verifies-first-zk-snark-proof "Byzantium upgrade")</u>.

## Giving consumers back control of their data
Our client <u>[Nuggets](https://nuggets.tokenhub.com/ "Nuggets")</u> is taking zero-knowledge a step further and is utilizing zero-knowledge storage to improve privacy of personal data in multiple ways, not just payments.

Trust is fundamental to every single business interaction. In order to do business, whether online or in the physical world, we need to know who we are dealing with and whether or not they will honour their promises. The problem is that this comes at the expense of privacy. In order to make a judgement about whether or not you can trust someone, you need to know about the kind of person they are, get personal data or even credit card numbers. Zero-knowledge storage, which is built into the Nuggets blockchain has the potential to make blockchain technology truly private.

With Nuggets it is possible for people to enter into financial agreements, create online accounts or verify your identity without ever having to reveal your personal details.

Nuggets brings back power to consumers over their personal data. However, for the other side of the equation this is convenient, too. Nuggets allows, for example retailers (<u>[such as the third-largest online retailer JD.com](https://medium.nuggets.life/jd-com-nuggets-the-future-of-e-commerce-is-here-a1bed085ca1e "such as the third-largest online retailer JD.com"))</u>, to do business without relying on personal data. This is especially relevant in the context of the upcoming <u>[European data protection regulation GDPR](https://www.forbes.com/sites/rganatra/2018/02/28/getting-ready-for-gdpr/3/#499a95ec4be1 "European data protection regulation GDPR")</u> which includes fines of up to 4% of a company’s gross revenues if they do not comply.
