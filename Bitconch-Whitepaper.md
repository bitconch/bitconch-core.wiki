# A Newly Distributed Web Protocol Based on an Innovative Proof of Reputation (PoR) Consensus Algorithm
> An introduction to the Bitconch project

## Synopsis 
Bitconch is a 100,000+ TPS high-speed public chain and compatible with Ethereum Smart Contracts. On October 3, 2018, the MVP test results were released to the world. In the distributed node public network environment of five different countries, the peak speed reached up to 120,000 TPS, which is the fastest blockchain under the same operating conditions at present.

In terms of performance, Bitconch proposed an innovative PoR (Proof of Reputation) consensus algorithm, which uses bitconch reputation (Bit-R) value to select the integrity node to effectively anti-centralization, and improves the consensus efficiency through PBFT. The innovative BLAZE technology promotes parallel processing efficiency, and achieves multi-node collaboration through sharding technology. It is the fastest basic public chain under the same conditions known worldwide.

In terms of security, the POR consensus algorithm and the Bit-R reputation system make the system have good fault tolerance, anti double-spending attack and anti sybil attack. In order to effectively combat centralization and prevent a few nodes from cooperating with each other, the Bitconch will allow more high-level users to participate and gain system benefits by expanding candidate pools, increasing the cost of doing evil, and unifying the reputation.

Bit-R reputation system is another important innovation of Bitconch. It represents the credibility, contribution and activity of users in the blockchain world. It consists of three dimensions: user behavior, time (coin age) and computing power contribution. Bit-R can provide developers with accurate user behavior images while satisfying user privacy protection. At the same time, it also provides executive standards for developers to launch lightning networks (high-frequency offline transactions). Bit-R reputation is important in user incentives, node incentives, community governance, and ecological sustainability.

In addition to the various development tools based on the Bit-R reputation value described above, the Bitconch is also compatible with Ethereum's Solidity, Golang
and other multi-language smart contracts.

In terms of ecological construction, Bitconch built a traffic interaction platform through economic models. Developers and community leaders with a large number of customers will become trusted nodes of consensus and receive system rewards by contributing traffic. Developers without initial traffic can get more user trial opportunities with great products, because users have the motivation and enthusiasm to try various DAPP applications in order to increase social activity. Therefore, Bitconch is centered on Bit-R credit incentives, forming a synergy between developers, communities, and users, enabling Bitconch Ecology to achieve sustainable development in the future.

## Chapter 1 - Background and industry pain points
### The battle of the public chain
The public chain can be roughly divided into two categories: big-quantity low-frequency trading and high-frequency small-micro trading. The technical requirements for scalability, security, and decentralization are different, and the application scenarios for services can be different. The matching economic models and business models are different, especially in node consensus, traffic incentives, and community governance. etc. The development of the high-frequency small-micro-transaction public chain is the most difficult, but the scope of application is also the most extensive. The Application scenario and the underlying technical requirements are shown in Figure 1.￼
 (image)

### Basis of the public chain - high performance
The public chain serves as the underlying infrastructure for various DApp applications. Only by building a high-speed, stable basic public chain can the side chain and smart contracts of various landing applications be available to the underlying operating system, which is the soil and cornerstone for the killer application.
￼
Speed is the basis of the public chain, especially when the tens of millions of applications run, high throughput, high concurrency, stability, and security are important factors in determining the user experience. At present, the speed of most mainstream public chains is between tens to thousands of TPS (Transaction per second), and it is difficult to meet the technical requirements for speed and concurrency of large-scale applications. E.g: Ethereum: 15~20 TPS
* Cardano: ≈ 300 TPS
* IOTA: ≈ 800 TPS
* NEO: 1,000 TPS
* EOS: ≈ 3,900 TPS

Looking at some centralized applications, the transaction speed should
meet at least tens of thousands of TPS. E.g:
* Visa/MasterCard: 24,000 TPS
* Facebook Facebook: 52,000 TPS
* Stock market: 100,000 TPS
* Alipay: 250,000 TPS

### Pain points in the public chain - ecology and users
At present, the lack of killer applications in the blockchain field has become one of the main factors limiting the development of blockchain. Global users are expected to be around 20 million. The most active application in the existing DApp on Ethereum is Etheremon. Take the data of October 17, 2018 as an example. The number of active people in 24 hours is only 496. To increase future users requires a killer application as a medium to gradually complete the user's education and transformation.
Why should a developer with built-in traffic run his own killer application on this public chain? This problem has become a great challenge for all public chains. In the open source world of blockchain, replication and plagiarism are normalized. The first-mover advantage of technology will be quickly used by other projects as the open source of the project is used, and even on the shoulders of the predecessors to optimize and surpass. To become the mainstream public chain of the world's first echelon, not only does the underlying technology require core competitiveness in performance, but also economic models and business models that support sustainable ecological construction, attract and reward developers with their own users. Participate in ecological construction and breed more killer applications. Whether the rapid integration of users and the generation of killer applications is the key to the success of a public chain.
The essence of commercial competition is users competition. Under the premise of low technical barriers, whether the economic model can help the value of running the certificate, whether the business model can attract developers and incentive users, and community governance effectiveness.

## Chapter 2: Innovative POR consensus Agreement
The Bitconch has released the MVP test report [1] to the world on October 3, 2018. At five distributed nodes (New York, Amsterdam, Frankfurt, Singapore, Beijing), the peak speed exceeds 120,000 TPS. It is the fastest known block chain under the same operating conditions. The purpose of this MVP test is to prove and demonstrate that the innovative PoR consensus algorithm proposed by Bitconch can be successfully implemented, and can achieve the high performance target of 100,000 TPS. MVP is an important milestone in the development of the Bitconch technology. This MVP demonstrates the synergistic effect of the two core algorithms PBFT and BLAZE in the PoR consensus. Sharding technology will be implemented step by step in future versions, which will further increase system performance.
The high performance of the Bitconchchain benefits from the breakthrough innovative PoR consensus protocol developed by the Bitconchteam, which consists of four parts:
* Innovative Bit-R reputation quantification system: used to select the integrity node and effectively resist centralization
* Byzantine fault-tolerant process based on PBFT: improving consensus efficiency
* Innovative BLAZE technology: improve parallel processing efficiency
* SHARDING data fragmentation technology: achieve multi-node collaboration