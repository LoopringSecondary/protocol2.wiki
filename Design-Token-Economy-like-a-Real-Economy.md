
In a real economy, governments use interest rates and tax rates to control the entire economy. In Loopring's token economy, maybe we can do similar things.

Lets first define two types of tax rates. 1) consumer tax rate (CTR)and 2) income tax rate (ITR).

If order pays *x* to the miner, the order will actually spend `(1+CTR) * x`; and the miner will actually receive `(1-ITR) * x`. The total tax would be `(CTR + ITR) * x`. 

For different currency, we can define a different CTR and ITR, Here I propose the following:


Token  | CTR | ITR
------------------------- | --- | -------------
LRC                       | 0%  | 2.5%
WETH                      | 20% | 10%
tokenS (any other ERC20)  | 50% | 20%

Tax is used to buy LRC from the market to burn, if the tax is paid in LRC, they are burned directly.

![TaxTable](images/tax-table.jpg)