### 1
> In file PassiveInvestment.sol, there is a mapping named `portfolio` to map from ITIN code of portfolio tokens to their price. I'm not sure if we would need this mapping since the oracle will just send the price averaged from the market price of those tokens to update the _tokenPricevariable in the contract and that should be sufficient. Imho, maintaining this mapping would increase the gas costs when updating _tokenPrice. So, I would like to hear your opinion on this as well.

You are correct, for the price query we do not need a mapping. We solely need a mapping for the selection of tokens in the Index. ITSA will provide the selection (e.g. 5 random tokens from ITSA from the category DEFI) and the smart contract will manage the investment, accounting of funds, and price queries to a price oracle. Do you think we should use ITSA as an oracle for both? Prices and Selection?

![210408-victor-2-1](https://user-images.githubusercontent.com/16328682/114025285-40c24080-9875-11eb-96d1-b4ed6bf3bbfc.png)


### 2
> Additionally, I have some extra ideas to enhance the contracts such as the ability to burn tokens, which will reduce the total supply, if the users would like to. Furthermore, the ability to pause token transfers and investments in case there is any emergency coming along the way would be helpful as well, I believe. And also if these contracts should be managed by multiple entities, we could also support role management. However, I'm still not sure if these additional features are required or important for our case. So, it would be helpful if you could give some input on these ideas as well. 

All of the mentioned features are rather nice to have, the most promising is the pausing of token transfers. Ask yourselves from a product view: Are these features mandatorily required by regulation, customer or operational reasons? In case of doubt, leave the feature out :-)

### General notes
I propose to focus in our next alignment on the architecture of oracles for selecting the sub-universe of potential tokens and querying their data. I believe we have to split those services.

![210408-victor-2-2](https://user-images.githubusercontent.com/16328682/114025324-491a7b80-9875-11eb-8b71-bb5d6cd303ba.png)