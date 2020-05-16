WIP

Following are the test results that demonstrate the functionality of the Optino Ethereum smart contracts.

<br />

<hr />

## Capped Call Workflow

### Initial Call Workflow Setup

```
priceFeed1Value ETH/USD=190.901
priceFeed2Value MKR/ETH=1.695

---------- Deploy Group #2 - Setup ----------
 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                                       2                              3
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.099991349100000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.000000000000000000           0.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.000712281600000000     1000000.000000000000000000     1000000.000000000000000000 seller1
                                                                                    0.000000000000000000           0.000000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer1
                                                                                    0.000000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer2
                                                                                    0.000000000000000000           0.000000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                    0.000000000000000000           0.000000000000000000
 8 0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xd46b78d9a58a15667889b9f38c63ef05b088e8b5        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0xd4bbf07281e6da25b961766635c7ccca82b14351        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x1d82a66b23c73f4e45a813962eb01e5dd680aafa        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x8244333e424f27d9992f55be2ab362de4203ef61        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0x60c8e00dafb889136ebd2dc558d0d00a69b7a84b        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
```

<br />

### Minting Call Optino And Cover Tokens

* Seller mints 10 call Optinos and Cover tokens with strike 150 and call cap 300, escrowing WETH in the Cover token contract

```
---------- Mint Optino Group #1 ----------
calcCollateralAndFee: ["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","5000000000000000000","5000000000000000","190901000000000000000","18"]
getOptinoTokens start
got SeriesAdded 0 #740 {"pairKey":"0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3","seriesKey":"0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","pairIndex":"0","seriesIndex":"0","data":["0","1589597346","150000000000000000000","300000000000000000000"],"optinoToken":"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","coverToken":"0x6a2c33659cd50faf7d84c4da1a869689696dfcec"}
 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                          zOPT0003000005                 zCOV0003000005
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.111972375000000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.005000000000000000           0.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.012693307500000000      999994.995000000000000000     1000000.000000000000000000 seller1
                                                                                   10.000000000000000000          10.000000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer1
                                                                                    0.000000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer2
                                                                                    0.000000000000000000           0.000000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                    0.000000000000000000           0.000000000000000000
 8 0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xd46b78d9a58a15667889b9f38c63ef05b088e8b5        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0xd4bbf07281e6da25b961766635c7ccca82b14351        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x1d82a66b23c73f4e45a813962eb01e5dd680aafa        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x8244333e424f27d9992f55be2ab362de4203ef61        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0x60c8e00dafb889136ebd2dc558d0d00a69b7a84b        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
15 0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken
                                                                                    0.000000000000000000           0.000000000000000000
16 0x6a2c33659cd50faf7d84c4da1a869689696dfcec        0.000000000000000000           5.000000000000000000           0.000000000000000000 CoverToken
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                   10.000000000000000000          10.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------

PASS Mint Optino Group #1 - optinoFactory.mint(BASE, QUOTE, priceFeed1, 10, ...)
mintOptinoGroup1_1Tx status=0x1 Success gas=5000000 gasUsed=1479139 costETH=0.0119810259 costUSD=2.354391399609 @ ETH/USD=196.51 gasPrice=8.1 gwei block=740 txIx=0 txId=0xba2600b08cdb92b5e502c1d3cb5badcbd6638ec976346ac585d975e29fa67f7e @ 1589597344 Sat, 16 May 2020 02:49:04 GMT

optinoFactoryContractAddress=OptinoFactory:0x60c8
optinoFactory.owner/new=deployer:0xa11a/null:0x0000
optinoFactory.optinoTokenTemplate=OptinoToken Template:0xd46b
optinoFactory.message/fee='v0.972-testnet-pre-release'/0.1%
optinoFactory.feedLength=2
optinoFactory.getFeedByIndex(0). ["0xd4bbf07281e6da25b961766635c7ccca82b14351","Maker ETH/USD",["1","18","0"],"190901000000000000000",true,"255","1589597344"]
optinoFactory.getFeedByIndex(1). ["0x1d82a66b23c73f4e45a813962eb01e5dd680aafa","Maker MKR/ETH",["1","18","0"],"1695000000000000000",true,"255","1589597344"]
optinoFactory.pairLength=1
optinoToken.getPairByIndex(0)=["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
optinoFactory.getPairByIndex(0). pairKey=0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3, baseToken='WETH' 'Wrapped Ether (18 dp)':0x93da, quoteToken='USDx' 'USD x (18 dp)':0x8316, feed0=PriceFeed 1:0xd4bb, feed1=null:0x0000, feedParameters=255,255,255,255,0,0
optinoFactory.seriesLength(0)=1
  optinoFactory.getSeriesByIndex(0, 0). seriesKey=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471, pairKey=0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3, callPut=0, expiry=1589597346, strike=150, bound=300, spot=0, timestamp=1589597344, optinoToken=0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245, coverToken=0x6a2c33659cd50faf7d84c4da1a869689696dfcec
    token: OptinoToken:0x27eb
      .owner/new=OptinoFactory:0x60c8/null:0x0000
      .details='zOPT0003000005' 'Capped Call Optino 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
      .totalSupply=10
      .seriesKey/seriesNumber=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471/3000005
      .isCover/optinoPair=false/CoverToken:0x6a2c
      .collateralToken/decimals: 'WETH' 'Wrapped Ether (18 dp)':0x93da/18
      .pairData: ["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0","1589597346","150000000000000000000","300000000000000000000","0"],"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","0x6a2c33659cd50faf7d84c4da1a869689696dfcec"]
      .closedOrSettled=0
      .currentSpot/currentPayoff(1)=190.901/0.214252413554669697
      .spot/payoff(1)=0/0
      .LogInfo 0 #740 note=initOptinoToken addr=OptinoFactory:0x60c8 number=0
    token: CoverToken:0x6a2c
      .owner/new=OptinoFactory:0x60c8/null:0x0000
      .details='zCOV0003000005' 'Capped Call Cover 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
      .totalSupply=10
      .seriesKey/seriesNumber=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471/3000005
      .isCover/optinoPair=true/OptinoToken:0x27eb
      .collateralToken/decimals: 'WETH' 'Wrapped Ether (18 dp)':0x93da/18
      .pairData: ["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0","1589597346","150000000000000000000","300000000000000000000","0"],"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","0x6a2c33659cd50faf7d84c4da1a869689696dfcec"]
      .closedOrSettled=0
      .currentSpot/currentPayoff(1)=190.901/0.285747586445330303
      .spot/payoff(1)=0/0
      .LogInfo 0 #740 note=initOptinoToken addr=OptinoFactory:0x60c8 number=0
PairAdded 0 #740 {"pairKey":"0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3","pairIndex":"0","pair":["0xe1eaf7e6e90fe1b15f6cd157645c1cab8ce85692","0x"],"feeds":["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],"feedParameters":["255","255","255","255","0","0"]}
SeriesAdded 0 #740 {"pairKey":"0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3","seriesKey":"0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","pairIndex":"0","seriesIndex":"0","data":["0","1589597346","150000000000000000000","300000000000000000000"],"optinoToken":"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","coverToken":"0x6a2c33659cd50faf7d84c4da1a869689696dfcec"}
OptinoMinted 0 #740 seriesKey=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471 optinoToken=OptinoToken:0x27eb coverToken=CoverToken:0x6a2c tokens=10 collateralToken='WETH' 'Wrapped Ether (18 dp)':0x93da collateral=5 ownerFee=0.005 uiFee=0
LogInfo 0 #740 note=_getSeriesCurrentSpot A _feedDecimals0 addr=seller1:0xa22a number=18
LogInfo 1 #740 note=_getSeriesCurrentSpot A _feedType0 addr=seller1:0xa22a number=1
LogInfo 2 #740 note=getSeriesCurrentSpot A _spot0 addr=seller1:0xa22a number=190901000000000000000
LogInfo 3 #740 note=_getSeriesCurrentSpot C _currentSpot 1 feed addr=seller1:0xa22a number=190901000000000000000
LogInfo 4 #740 note=computeRequiredCollateral A _feedDecimals0 addr=seller1:0xa22a number=18
LogInfo 5 #740 note=computeRequiredCollateral A _feedType0 addr=seller1:0xa22a number=1
LogInfo 6 #740 note=computeRequiredCollateral A _currentSpot addr=seller1:0xa22a number=190901000000000000000
LogInfo 7 #740 note=computeRequiredCollateral results addr='WETH' 'Wrapped Ether (18 dp)':0x93da number=5000000000000000000

token0ContractAddress='WETH' 'Wrapped Ether (18 dp)':0x93da
token0.owner/new=deployer:0xa11a/null:0x0000
token0.details='WETH' 'Wrapped Ether (18 dp)' 18 dp
token0.totalSupply=4000000
token0.Transfer 0 #740 from=seller1:0xa22a to=CoverToken:0x6a2c tokens=5
token0.Transfer 1 #740 from=seller1:0xa22a to=deployer:0xa11a tokens=0.005

token1ContractAddress='USDx' 'USD x (18 dp)':0x8316
token1.owner/new=deployer:0xa11a/null:0x0000
token1.details='USDx' 'USD x (18 dp)' 18 dp
token1.totalSupply=4000000

token2ContractAddress=OptinoToken:0x27eb
token2.owner/new=OptinoFactory:0x60c8/null:0x0000
token2.details='zOPT0003000005' 'Capped Call Optino 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
token2.totalSupply=10
token2.Transfer 0 #740 from=null:0x0000 to=seller1:0xa22a tokens=10

token3ContractAddress=CoverToken:0x6a2c
token3.owner/new=OptinoFactory:0x60c8/null:0x0000
token3.details='zCOV0003000005' 'Capped Call Cover 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
token3.totalSupply=10
token3.Transfer 0 #740 from=null:0x0000 to=seller1:0xa22a tokens=10
```

<br/ >

### Closing Out Call Optino And Cover Tokens

* Seller closes 7.5 call Optinos tokens against 7.5 Cover tokens to release the backing collateral

```
---------- Close Optino & Cover ----------
 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                          zOPT0003000005                 zCOV0003000005
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.113316602400000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.005000000000000000           0.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.014037534900000000      999998.745000000000000000     1000000.000000000000000000 seller1
                                                                                    2.500000000000000000           2.500000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer1
                                                                                    0.000000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer2
                                                                                    0.000000000000000000           0.000000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                    7.500000000000000000           7.500000000000000000
 8 0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xd46b78d9a58a15667889b9f38c63ef05b088e8b5        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0xd4bbf07281e6da25b961766635c7ccca82b14351        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x1d82a66b23c73f4e45a813962eb01e5dd680aafa        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x8244333e424f27d9992f55be2ab362de4203ef61        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0x60c8e00dafb889136ebd2dc558d0d00a69b7a84b        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
15 0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken
                                                                                    0.000000000000000000           0.000000000000000000
16 0x6a2c33659cd50faf7d84c4da1a869689696dfcec        0.000000000000000000           1.250000000000000000           0.000000000000000000 CoverToken
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                   10.000000000000000000          10.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------

PASS Close Optino & Cover - optino.close(7.5)
closeGroup1_1Tx status=0x1 Success gas=2000000 gasUsed=165954 costETH=0.0013442274 costUSD=0.264154126374 @ ETH/USD=196.51 gasPrice=8.1 gwei block=743 txIx=0 txId=0xe3170a84b3b0954cda81e5dae62dcac00f1e4bdd5de9732d2e6eaf1a048c5b6e @ 1589597347 Sat, 16 May 2020 02:49:07 GMT

priceFeedContractAddress=PriceFeed 2:0x1d82
priceFeed.peek=0x0000000000000000000000000000000000000000000000001785d984fe498000,true
priceFeed.value=1.695 ETH/USD
priceFeed.hasValue=true
SetValue 0 #738 value=1.695 hasValue=true

priceFeedAdaptorContractAddress=PriceFeedAdaptor on PriceFeed1:0x8244
priceFeedAdaptor.sourceAddress=0xd4bbf07281e6da25b961766635c7ccca82b14351
priceFeedAdaptor.spot=["190901000000000000000",true]

optinoFactoryContractAddress=OptinoFactory:0x60c8
optinoFactory.owner/new=deployer:0xa11a/null:0x0000
optinoFactory.optinoTokenTemplate=OptinoToken Template:0xd46b
optinoFactory.message/fee='v0.972-testnet-pre-release'/0.1%
optinoFactory.feedLength=2
optinoFactory.getFeedByIndex(0). ["0xd4bbf07281e6da25b961766635c7ccca82b14351","Maker ETH/USD",["1","18","0"],"190901000000000000000",true,"255","1589597347"]
optinoFactory.getFeedByIndex(1). ["0x1d82a66b23c73f4e45a813962eb01e5dd680aafa","Maker MKR/ETH",["1","18","0"],"1695000000000000000",true,"255","1589597347"]
optinoFactory.pairLength=1
optinoToken.getPairByIndex(0)=["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
optinoFactory.getPairByIndex(0). pairKey=0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3, baseToken='WETH' 'Wrapped Ether (18 dp)':0x93da, quoteToken='USDx' 'USD x (18 dp)':0x8316, feed0=PriceFeed 1:0xd4bb, feed1=null:0x0000, feedParameters=255,255,255,255,0,0
optinoFactory.seriesLength(0)=1
  optinoFactory.getSeriesByIndex(0, 0). seriesKey=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471, pairKey=0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3, callPut=0, expiry=1589597346, strike=150, bound=300, spot=0, timestamp=1589597344, optinoToken=0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245, coverToken=0x6a2c33659cd50faf7d84c4da1a869689696dfcec
    token: OptinoToken:0x27eb
      .owner/new=OptinoFactory:0x60c8/null:0x0000
      .details='zOPT0003000005' 'Capped Call Optino 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
      .totalSupply=2.5
      .seriesKey/seriesNumber=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471/3000005
      .isCover/optinoPair=false/CoverToken:0x6a2c
      .collateralToken/decimals: 'WETH' 'Wrapped Ether (18 dp)':0x93da/18
      .pairData: ["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0","1589597346","150000000000000000000","300000000000000000000","0"],"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","0x6a2c33659cd50faf7d84c4da1a869689696dfcec"]
      .closedOrSettled=7.5
      .currentSpot/currentPayoff(1)=190.901/0.214252413554669697
      .spot/payoff(1)=0/0
    token: CoverToken:0x6a2c
      .owner/new=OptinoFactory:0x60c8/null:0x0000
      .details='zCOV0003000005' 'Capped Call Cover 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
      .totalSupply=2.5
      .seriesKey/seriesNumber=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471/3000005
      .isCover/optinoPair=true/OptinoToken:0x27eb
      .collateralToken/decimals: 'WETH' 'Wrapped Ether (18 dp)':0x93da/18
      .pairData: ["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0","1589597346","150000000000000000000","300000000000000000000","0"],"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","0x6a2c33659cd50faf7d84c4da1a869689696dfcec"]
      .closedOrSettled=7.5
      .currentSpot/currentPayoff(1)=190.901/0.285747586445330303
      .spot/payoff(1)=0/0
      .Close 0 #743 optinoToken=OptinoToken:0x27eb coverToken=CoverToken:0x6a2c tokenOwner=seller1:0xa22a tokens=7.5 collateralRefunded=3.75

token0ContractAddress='WETH' 'Wrapped Ether (18 dp)':0x93da
token0.owner/new=deployer:0xa11a/null:0x0000
token0.details='WETH' 'Wrapped Ether (18 dp)' 18 dp
token0.totalSupply=4000000
token0.Transfer 0 #743 from=CoverToken:0x6a2c to=seller1:0xa22a tokens=3.75

token1ContractAddress='USDx' 'USD x (18 dp)':0x8316
token1.owner/new=deployer:0xa11a/null:0x0000
token1.details='USDx' 'USD x (18 dp)' 18 dp
token1.totalSupply=4000000

token2ContractAddress=OptinoToken:0x27eb
token2.owner/new=OptinoFactory:0x60c8/null:0x0000
token2.details='zOPT0003000005' 'Capped Call Optino 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
token2.totalSupply=2.5
token2.Transfer 0 #743 from=seller1:0xa22a to=null:0x0000 tokens=7.5

token3ContractAddress=CoverToken:0x6a2c
token3.owner/new=OptinoFactory:0x60c8/null:0x0000
token3.details='zCOV0003000005' 'Capped Call Cover 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
token3.totalSupply=2.5
token3.Transfer 0 #743 from=seller1:0xa22a to=null:0x0000 tokens=7.5
```

<br />

### Call Optino Transfer And Settlement

* Seller transfers 1.25 Optino tokens to buyer1
* Seller transfers 1.25 Cover tokens to buyer2
* Seller settles remaining 1.25 Optino and Cover tokens after expiry
* Buyer1 settles 1.25 Optino tokens
* Buyer2 settles 1.25 Cover tokens

```
---------- Transfer, then settle Optino & Cover ----------
Waiting until 'optino.expiry()' at 1589597346+0s=Sat May 16 2020 12:49:07 GMT+1000 (AEST) now=Sat May 16 2020 12:49:08 GMT+1000 (AEST)
Waited until 'optino.expiry()' at 1589597346+0s=Sat May 16 2020 12:49:07 GMT+1000 (AEST) now=Sat May 16 2020 12:49:08 GMT+1000 (AEST)

 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                          zOPT0003000005                 zCOV0003000005
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.116009147700000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.005000000000000000           0.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.016730080200000000      999999.370000000000000000     1000000.000000000000000000 seller1
                                                                                    0.000000000000000000           0.000000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer1
                                                                                    1.250000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer2
                                                                                    0.000000000000000000           1.250000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                    8.750000000000000000           8.750000000000000000
 8 0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xd46b78d9a58a15667889b9f38c63ef05b088e8b5        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0xd4bbf07281e6da25b961766635c7ccca82b14351        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x1d82a66b23c73f4e45a813962eb01e5dd680aafa        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x8244333e424f27d9992f55be2ab362de4203ef61        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0x60c8e00dafb889136ebd2dc558d0d00a69b7a84b        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
15 0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken
                                                                                    0.000000000000000000           0.000000000000000000
16 0x6a2c33659cd50faf7d84c4da1a869689696dfcec        0.000000000000000000           0.625000000000000000           0.000000000000000000 CoverToken
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                   10.000000000000000000          10.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------

PASS Transfer, then settle Optino & Cover - seller1 -> optino.transfer(buyer1, 1.25)
transferThenSettleGroup1_1Tx status=0x1 Success gas=1000000 gasUsed=51726 costETH=0.0004189806 costUSD=0.082333877706 @ ETH/USD=196.51 gasPrice=8.1 gwei block=746 txIx=0 txId=0xd16a7fc9bced54a317fc9371d0590a51f27109b9bdc12f5953ba0d068548672d @ 1589597350 Sat, 16 May 2020 02:49:10 GMT
PASS Transfer, then settle Optino & Cover - seller1 -> cover.transfer(buyer2, 1.25)
transferThenSettleGroup1_2Tx status=0x1 Success gas=1000000 gasUsed=51726 costETH=0.0004189806 costUSD=0.082333877706 @ ETH/USD=196.51 gasPrice=8.1 gwei block=746 txIx=1 txId=0x847b01e8334b1c003cac96fd9d1e00de2770afb774933d20557a65019e8d0707 @ 1589597350 Sat, 16 May 2020 02:49:10 GMT
PASS Transfer, then settle Optino & Cover - seller1 -> optino.settle()
transferThenSettleGroup1_4Tx status=0x1 Success gas=2000000 gasUsed=228961 costETH=0.0018545841 costUSD=0.364444321491 @ ETH/USD=196.51 gasPrice=8.1 gwei block=748 txIx=0 txId=0xb811765bdea7293c6912fba8b8c7a0a01c66eef59c470cf901cd3e5d20df4598 @ 1589597352 Sat, 16 May 2020 02:49:12 GMT

priceFeedContractAddress=PriceFeed 2:0x1d82
priceFeed.peek=0x0000000000000000000000000000000000000000000000001785d984fe498000,true
priceFeed.value=1.695 ETH/USD
priceFeed.hasValue=true

priceFeedAdaptorContractAddress=PriceFeedAdaptor on PriceFeed1:0x8244
priceFeedAdaptor.sourceAddress=0xd4bbf07281e6da25b961766635c7ccca82b14351
priceFeedAdaptor.spot=["190901000000000000000",true]

optinoFactoryContractAddress=OptinoFactory:0x60c8
optinoFactory.owner/new=deployer:0xa11a/null:0x0000
optinoFactory.optinoTokenTemplate=OptinoToken Template:0xd46b
optinoFactory.message/fee='v0.972-testnet-pre-release'/0.1%
optinoFactory.feedLength=2
optinoFactory.getFeedByIndex(0). ["0xd4bbf07281e6da25b961766635c7ccca82b14351","Maker ETH/USD",["1","18","0"],"190901000000000000000",true,"255","1589597352"]
optinoFactory.getFeedByIndex(1). ["0x1d82a66b23c73f4e45a813962eb01e5dd680aafa","Maker MKR/ETH",["1","18","0"],"1695000000000000000",true,"255","1589597352"]
optinoFactory.pairLength=1
optinoToken.getPairByIndex(0)=["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
optinoFactory.getPairByIndex(0). pairKey=0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3, baseToken='WETH' 'Wrapped Ether (18 dp)':0x93da, quoteToken='USDx' 'USD x (18 dp)':0x8316, feed0=PriceFeed 1:0xd4bb, feed1=null:0x0000, feedParameters=255,255,255,255,0,0
optinoFactory.seriesLength(0)=1
  optinoFactory.getSeriesByIndex(0, 0). seriesKey=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471, pairKey=0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3, callPut=0, expiry=1589597346, strike=150, bound=300, spot=190.901, timestamp=1589597352, optinoToken=0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245, coverToken=0x6a2c33659cd50faf7d84c4da1a869689696dfcec
    token: OptinoToken:0x27eb
      .owner/new=OptinoFactory:0x60c8/null:0x0000
      .details='zOPT0003000005' 'Capped Call Optino 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
      .totalSupply=1.25
      .seriesKey/seriesNumber=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471/3000005
      .isCover/optinoPair=false/CoverToken:0x6a2c
      .collateralToken/decimals: 'WETH' 'Wrapped Ether (18 dp)':0x93da/18
      .pairData: ["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0","1589597346","150000000000000000000","300000000000000000000","190901000000000000000"],"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","0x6a2c33659cd50faf7d84c4da1a869689696dfcec"]
      .closedOrSettled=8.75
      .currentSpot/currentPayoff(1)=190.901/0.214252413554669697
      .spot/payoff(1)=190.901/0.214252413554669697
    token: CoverToken:0x6a2c
      .owner/new=OptinoFactory:0x60c8/null:0x0000
      .details='zCOV0003000005' 'Capped Call Cover 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
      .totalSupply=1.25
      .seriesKey/seriesNumber=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471/3000005
      .isCover/optinoPair=true/OptinoToken:0x27eb
      .collateralToken/decimals: 'WETH' 'Wrapped Ether (18 dp)':0x93da/18
      .pairData: ["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0","1589597346","150000000000000000000","300000000000000000000","190901000000000000000"],"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","0x6a2c33659cd50faf7d84c4da1a869689696dfcec"]
      .closedOrSettled=8.75
      .currentSpot/currentPayoff(1)=190.901/0.285747586445330303
      .spot/payoff(1)=190.901/0.285747586445330303
      .Payoff 0 #748 optinoOrCoverToken=OptinoToken:0x27eb tokenOwner=seller1:0xa22a tokens=1.25 collateralPaid=0.267815516943337122
      .Payoff 1 #748 optinoOrCoverToken=CoverToken:0x6a2c tokenOwner=seller1:0xa22a tokens=1.25 collateralPaid=0.357184483056662878
SeriesSpotUpdated 0 #748 {"seriesKey":"0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","spot":"190901000000000000000"}
LogInfo 0 #748 note=_getSeriesCurrentSpot A _feedDecimals0 addr=CoverToken:0x6a2c number=18
LogInfo 1 #748 note=_getSeriesCurrentSpot A _feedType0 addr=CoverToken:0x6a2c number=1
LogInfo 2 #748 note=getSeriesCurrentSpot A _spot0 addr=CoverToken:0x6a2c number=190901000000000000000
LogInfo 3 #748 note=_getSeriesCurrentSpot C _currentSpot 1 feed addr=CoverToken:0x6a2c number=190901000000000000000

token0ContractAddress='WETH' 'Wrapped Ether (18 dp)':0x93da
token0.owner/new=deployer:0xa11a/null:0x0000
token0.details='WETH' 'Wrapped Ether (18 dp)' 18 dp
token0.totalSupply=4000000
token0.Transfer 0 #748 from=CoverToken:0x6a2c to=seller1:0xa22a tokens=0.267815516943337122
token0.Transfer 1 #748 from=CoverToken:0x6a2c to=seller1:0xa22a tokens=0.357184483056662878

token1ContractAddress='USDx' 'USD x (18 dp)':0x8316
token1.owner/new=deployer:0xa11a/null:0x0000
token1.details='USDx' 'USD x (18 dp)' 18 dp
token1.totalSupply=4000000

token2ContractAddress=OptinoToken:0x27eb
token2.owner/new=OptinoFactory:0x60c8/null:0x0000
token2.details='zOPT0003000005' 'Capped Call Optino 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
token2.totalSupply=1.25
token2.Transfer 0 #746 from=seller1:0xa22a to=buyer1:0xa44a tokens=1.25
token2.Transfer 1 #748 from=seller1:0xa22a to=null:0x0000 tokens=1.25

token3ContractAddress=CoverToken:0x6a2c
token3.owner/new=OptinoFactory:0x60c8/null:0x0000
token3.details='zCOV0003000005' 'Capped Call Cover 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
token3.totalSupply=1.25
token3.Transfer 0 #746 from=seller1:0xa22a to=buyer2:0xa55a tokens=1.25
token3.Transfer 1 #748 from=seller1:0xa22a to=null:0x0000 tokens=1.25

 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                          zOPT0003000005                 zCOV0003000005
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.117932444100000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.005000000000000000           0.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.016730080200000000      999999.370000000000000000     1000000.000000000000000000 seller1
                                                                                    0.000000000000000000           0.000000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844       -0.001011106800000000     1000000.267815516943337122     1000000.000000000000000000 buyer1
                                                                                    0.000000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea       -0.000912189600000000     1000000.357184483056662878     1000000.000000000000000000 buyer2
                                                                                    0.000000000000000000           0.000000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                   10.000000000000000000          10.000000000000000000
 8 0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xd46b78d9a58a15667889b9f38c63ef05b088e8b5        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0xd4bbf07281e6da25b961766635c7ccca82b14351        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x1d82a66b23c73f4e45a813962eb01e5dd680aafa        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x8244333e424f27d9992f55be2ab362de4203ef61        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0x60c8e00dafb889136ebd2dc558d0d00a69b7a84b        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
15 0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken
                                                                                    0.000000000000000000           0.000000000000000000
16 0x6a2c33659cd50faf7d84c4da1a869689696dfcec        0.000000000000000000           0.000000000000000000           0.000000000000000000 CoverToken
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                   10.000000000000000000          10.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------

PASS Transfer, then settle Optino & Cover - buyer1 -> optino.settle()
transferThenSettleGroup1_5Tx status=0x1 Success gas=2000000 gasUsed=124828 costETH=0.0010111068 costUSD=0.198692597268 @ ETH/USD=196.51 gasPrice=8.1 gwei block=751 txIx=0 txId=0xf408ac993e3dfe738470b122cdaa129ff517d732fd0fb24977573bc4803a24f4 @ 1589597355 Sat, 16 May 2020 02:49:15 GMT
PASS Transfer, then settle Optino & Cover - buyer2 -> optino.settle()
transferThenSettleGroup1_6Tx status=0x1 Success gas=2000000 gasUsed=112616 costETH=0.0009121896 costUSD=0.179254378296 @ ETH/USD=196.51 gasPrice=8.1 gwei block=753 txIx=0 txId=0x52ab6b330b7abe5cd1589e040af3b962907d6b8a05d906b6d693907611788f05 @ 1589597357 Sat, 16 May 2020 02:49:17 GMT

optinoFactoryContractAddress=OptinoFactory:0x60c8
optinoFactory.owner/new=deployer:0xa11a/null:0x0000
optinoFactory.optinoTokenTemplate=OptinoToken Template:0xd46b
optinoFactory.message/fee='v0.972-testnet-pre-release'/0.1%
optinoFactory.feedLength=2
optinoFactory.getFeedByIndex(0). ["0xd4bbf07281e6da25b961766635c7ccca82b14351","Maker ETH/USD",["1","18","0"],"190901000000000000000",true,"255","1589597357"]
optinoFactory.getFeedByIndex(1). ["0x1d82a66b23c73f4e45a813962eb01e5dd680aafa","Maker MKR/ETH",["1","18","0"],"1695000000000000000",true,"255","1589597357"]
optinoFactory.pairLength=1
optinoToken.getPairByIndex(0)=["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
optinoFactory.getPairByIndex(0). pairKey=0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3, baseToken='WETH' 'Wrapped Ether (18 dp)':0x93da, quoteToken='USDx' 'USD x (18 dp)':0x8316, feed0=PriceFeed 1:0xd4bb, feed1=null:0x0000, feedParameters=255,255,255,255,0,0
optinoFactory.seriesLength(0)=1
  optinoFactory.getSeriesByIndex(0, 0). seriesKey=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471, pairKey=0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3, callPut=0, expiry=1589597346, strike=150, bound=300, spot=190.901, timestamp=1589597352, optinoToken=0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245, coverToken=0x6a2c33659cd50faf7d84c4da1a869689696dfcec
    token: OptinoToken:0x27eb
      .owner/new=OptinoFactory:0x60c8/null:0x0000
      .details='zOPT0003000005' 'Capped Call Optino 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
      .totalSupply=0
      .seriesKey/seriesNumber=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471/3000005
      .isCover/optinoPair=false/CoverToken:0x6a2c
      .collateralToken/decimals: 'WETH' 'Wrapped Ether (18 dp)':0x93da/18
      .pairData: ["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0","1589597346","150000000000000000000","300000000000000000000","190901000000000000000"],"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","0x6a2c33659cd50faf7d84c4da1a869689696dfcec"]
      .closedOrSettled=10
      .currentSpot/currentPayoff(1)=190.901/0.214252413554669697
      .spot/payoff(1)=190.901/0.214252413554669697
    token: CoverToken:0x6a2c
      .owner/new=OptinoFactory:0x60c8/null:0x0000
      .details='zCOV0003000005' 'Capped Call Cover 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
      .totalSupply=0
      .seriesKey/seriesNumber=0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471/3000005
      .isCover/optinoPair=true/OptinoToken:0x27eb
      .collateralToken/decimals: 'WETH' 'Wrapped Ether (18 dp)':0x93da/18
      .pairData: ["0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0x93da709247c1f1e6ac6a79f8a1c0f1cce366d8c2","0x8316c07eeb0714e66a7aa83b9c018e56e14d83b7"],["0xd4bbf07281e6da25b961766635c7ccca82b14351","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x3ae4fe26f0eab6f72caab882701f198a77259d4e4c9c794afbcaca7906f4d471","0x78de9d9c9b075497ff0d4156bc893dc8fa38161166aa278d881a8eb23be045c3",["0","1589597346","150000000000000000000","300000000000000000000","190901000000000000000"],"0x27eb87ee36d79937427f0f1d1bc0b23b45ab6245","0x6a2c33659cd50faf7d84c4da1a869689696dfcec"]
      .closedOrSettled=10
      .currentSpot/currentPayoff(1)=190.901/0.285747586445330303
      .spot/payoff(1)=190.901/0.285747586445330303
      .Payoff 0 #751 optinoOrCoverToken=OptinoToken:0x27eb tokenOwner=buyer1:0xa44a tokens=1.25 collateralPaid=0.267815516943337122
      .Payoff 1 #753 optinoOrCoverToken=CoverToken:0x6a2c tokenOwner=buyer2:0xa55a tokens=1.25 collateralPaid=0.357184483056662878

token0ContractAddress='WETH' 'Wrapped Ether (18 dp)':0x93da
token0.owner/new=deployer:0xa11a/null:0x0000
token0.details='WETH' 'Wrapped Ether (18 dp)' 18 dp
token0.totalSupply=4000000
token0.Transfer 0 #751 from=CoverToken:0x6a2c to=buyer1:0xa44a tokens=0.267815516943337122
token0.Transfer 1 #753 from=CoverToken:0x6a2c to=buyer2:0xa55a tokens=0.357184483056662878

token1ContractAddress='USDx' 'USD x (18 dp)':0x8316
token1.owner/new=deployer:0xa11a/null:0x0000
token1.details='USDx' 'USD x (18 dp)' 18 dp
token1.totalSupply=4000000

token2ContractAddress=OptinoToken:0x27eb
token2.owner/new=OptinoFactory:0x60c8/null:0x0000
token2.details='zOPT0003000005' 'Capped Call Optino 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
token2.totalSupply=0
token2.Transfer 0 #751 from=buyer1:0xa44a to=null:0x0000 tokens=1.25

token3ContractAddress=CoverToken:0x6a2c
token3.owner/new=OptinoFactory:0x60c8/null:0x0000
token3.details='zCOV0003000005' 'Capped Call Cover 2020-05-16T02:49:06Z 150-300 Maker ETH/USD' 18 dp
token3.totalSupply=0
token3.Transfer 0 #753 from=buyer2:0xa55a to=null:0x0000 tokens=1.25
```

<br />

<hr />

## Floored Put Workflow

### Initial Put Workflow Setup

```
priceFeed1Value ETH/USD=190.901
priceFeed2Value MKR/ETH=1.695

---------- Deploy Group #2 - Setup ----------
 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                                       2                              3
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.099991154700000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.000000000000000000           0.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.000712087200000000     1000000.000000000000000000     1000000.000000000000000000 seller1
                                                                                    0.000000000000000000           0.000000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer1
                                                                                    0.000000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer2
                                                                                    0.000000000000000000           0.000000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                    0.000000000000000000           0.000000000000000000
 8 0x357dd5a228526d291be45f7c23af19cc3de44112        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xf327e604d17c3085872dc5c2760c99ff063a2166        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x4b90969d3d0cbb38439f6630d164ab97070cc752        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x16dffc53159cd63cbbf79d053c379ed2f2286fc2        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0xf53603348648c8d55be1c32741007ffe7f97feec        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
```

<br />

### Minting Put Optino And Cover Tokens

* Seller mints 10 put Optinos and Cover tokens with strike 200 with no put floor, escrowing USDx in the Cover token contract

```
---------- Mint Optino Group #1 ----------
calcCollateralAndFee: ["0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9","2e+21","2000000000000000000","190901000000000000000","18"]
getOptinoTokens start
got SeriesAdded 0 #780 {"pairKey":"0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b","seriesKey":"0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","pairIndex":"0","seriesIndex":"0","data":["1","1589597386","200000000000000000000","0"],"optinoToken":"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","coverToken":"0x99ed8adcfa2c840b5b02db3005320c125b066bf9"}
 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                          zOPT0003000005                 zCOV0003000005
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.111835088100000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.000000000000000000           2.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.012556020600000000     1000000.000000000000000000      997998.000000000000000000 seller1
                                                                                   10.000000000000000000          10.000000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer1
                                                                                    0.000000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer2
                                                                                    0.000000000000000000           0.000000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                    0.000000000000000000           0.000000000000000000
 8 0x357dd5a228526d291be45f7c23af19cc3de44112        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xf327e604d17c3085872dc5c2760c99ff063a2166        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x4b90969d3d0cbb38439f6630d164ab97070cc752        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x16dffc53159cd63cbbf79d053c379ed2f2286fc2        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0xf53603348648c8d55be1c32741007ffe7f97feec        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
15 0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken
                                                                                    0.000000000000000000           0.000000000000000000
16 0x99ed8adcfa2c840b5b02db3005320c125b066bf9        0.000000000000000000           0.000000000000000000        2000.000000000000000000 CoverToken
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                   10.000000000000000000          10.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------

PASS Mint Optino Group #1 - optinoFactory.mint(BASE, QUOTE, priceFeed1, 10, ...)
mintOptinoGroup1_1Tx status=0x1 Success gas=5000000 gasUsed=1462214 costETH=0.0118439334 costUSD=2.327451352434 @ ETH/USD=196.51 gasPrice=8.1 gwei block=780 txIx=0 txId=0x0fcfda1b6d353f18aafaaf4b47058c578238d00f3b1972f6a4e80d29e1e974d2 @ 1589597384 Sat, 16 May 2020 02:49:44 GMT

optinoFactoryContractAddress=OptinoFactory:0xf536
optinoFactory.owner/new=deployer:0xa11a/null:0x0000
optinoFactory.optinoTokenTemplate=OptinoToken Template:0xf327
optinoFactory.message/fee='v0.972-testnet-pre-release'/0.1%
optinoFactory.feedLength=2
optinoFactory.getFeedByIndex(0). ["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","Maker ETH/USD",["1","18","0"],"190901000000000000000",true,"255","1589597384"]
optinoFactory.getFeedByIndex(1). ["0x4b90969d3d0cbb38439f6630d164ab97070cc752","Maker MKR/ETH",["1","18","0"],"1695000000000000000",true,"255","1589597384"]
optinoFactory.pairLength=1
optinoToken.getPairByIndex(0)=["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
optinoFactory.getPairByIndex(0). pairKey=0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b, baseToken='WETH' 'Wrapped Ether (18 dp)':0x357d, quoteToken='USDx' 'USD x (18 dp)':0x2620, feed0=PriceFeed 1:0x50f9, feed1=null:0x0000, feedParameters=255,255,255,255,0,0
optinoFactory.seriesLength(0)=1
  optinoFactory.getSeriesByIndex(0, 0). seriesKey=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675, pairKey=0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b, callPut=1, expiry=1589597386, strike=200, bound=0, spot=0, timestamp=1589597384, optinoToken=0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab, coverToken=0x99ed8adcfa2c840b5b02db3005320c125b066bf9
    token: OptinoToken:0xf7ce
      .owner/new=OptinoFactory:0xf536/null:0x0000
      .details='zOPT0003000005' 'Vanilla Put Optino 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
      .totalSupply=10
      .seriesKey/seriesNumber=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675/3000005
      .isCover/optinoPair=false/CoverToken:0x99ed
      .collateralToken/decimals: 'USDx' 'USD x (18 dp)':0x2620/18
      .pairData: ["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["1","1589597386","200000000000000000000","0","0"],"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","0x99ed8adcfa2c840b5b02db3005320c125b066bf9"]
      .closedOrSettled=0
      .currentSpot/currentPayoff(1)=190.901/9.099
      .spot/payoff(1)=0/0
      .LogInfo 0 #780 note=initOptinoToken addr=OptinoFactory:0xf536 number=0
    token: CoverToken:0x99ed
      .owner/new=OptinoFactory:0xf536/null:0x0000
      .details='zCOV0003000005' 'Vanilla Put Cover 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
      .totalSupply=10
      .seriesKey/seriesNumber=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675/3000005
      .isCover/optinoPair=true/OptinoToken:0xf7ce
      .collateralToken/decimals: 'USDx' 'USD x (18 dp)':0x2620/18
      .pairData: ["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["1","1589597386","200000000000000000000","0","0"],"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","0x99ed8adcfa2c840b5b02db3005320c125b066bf9"]
      .closedOrSettled=0
      .currentSpot/currentPayoff(1)=190.901/190.901
      .spot/payoff(1)=0/0
      .LogInfo 0 #780 note=initOptinoToken addr=OptinoFactory:0xf536 number=0
PairAdded 0 #780 {"pairKey":"0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b","pairIndex":"0","pair":["0xc72235dfaa1f1493b44ff2e097da9257fe452adb","0x"],"feeds":["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],"feedParameters":["255","255","255","255","0","0"]}
SeriesAdded 0 #780 {"pairKey":"0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b","seriesKey":"0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","pairIndex":"0","seriesIndex":"0","data":["1","1589597386","200000000000000000000","0"],"optinoToken":"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","coverToken":"0x99ed8adcfa2c840b5b02db3005320c125b066bf9"}
OptinoMinted 0 #780 seriesKey=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675 optinoToken=OptinoToken:0xf7ce coverToken=CoverToken:0x99ed tokens=10 collateralToken='USDx' 'USD x (18 dp)':0x2620 collateral=2000 ownerFee=2 uiFee=0
LogInfo 0 #780 note=_getSeriesCurrentSpot A _feedDecimals0 addr=seller1:0xa22a number=18
LogInfo 1 #780 note=_getSeriesCurrentSpot A _feedType0 addr=seller1:0xa22a number=1
LogInfo 2 #780 note=getSeriesCurrentSpot A _spot0 addr=seller1:0xa22a number=190901000000000000000
LogInfo 3 #780 note=_getSeriesCurrentSpot C _currentSpot 1 feed addr=seller1:0xa22a number=190901000000000000000
LogInfo 4 #780 note=computeRequiredCollateral A _feedDecimals0 addr=seller1:0xa22a number=18
LogInfo 5 #780 note=computeRequiredCollateral A _feedType0 addr=seller1:0xa22a number=1
LogInfo 6 #780 note=computeRequiredCollateral A _currentSpot addr=seller1:0xa22a number=190901000000000000000
LogInfo 7 #780 note=computeRequiredCollateral results addr='USDx' 'USD x (18 dp)':0x2620 number=2e+21

token0ContractAddress='WETH' 'Wrapped Ether (18 dp)':0x357d
token0.owner/new=deployer:0xa11a/null:0x0000
token0.details='WETH' 'Wrapped Ether (18 dp)' 18 dp
token0.totalSupply=4000000

token1ContractAddress='USDx' 'USD x (18 dp)':0x2620
token1.owner/new=deployer:0xa11a/null:0x0000
token1.details='USDx' 'USD x (18 dp)' 18 dp
token1.totalSupply=4000000
token1.Transfer 0 #780 from=seller1:0xa22a to=CoverToken:0x99ed tokens=2000
token1.Transfer 1 #780 from=seller1:0xa22a to=deployer:0xa11a tokens=2

token2ContractAddress=OptinoToken:0xf7ce
token2.owner/new=OptinoFactory:0xf536/null:0x0000
token2.details='zOPT0003000005' 'Vanilla Put Optino 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
token2.totalSupply=10
token2.Transfer 0 #780 from=null:0x0000 to=seller1:0xa22a tokens=10

token3ContractAddress=CoverToken:0x99ed
token3.owner/new=OptinoFactory:0xf536/null:0x0000
token3.details='zCOV0003000005' 'Vanilla Put Cover 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
token3.totalSupply=10
token3.Transfer 0 #780 from=null:0x0000 to=seller1:0xa22a tokens=10
```

<br/ >

### Closing Out Put Optino And Cover Tokens

* Seller closes 7.5 put Optinos tokens against 7.5 Cover tokens to release the backing collateral

```
---------- Close Optino & Cover ----------
 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                          zOPT0003000005                 zCOV0003000005
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.113179493700000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.000000000000000000           2.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.013900426200000000     1000000.000000000000000000      999498.000000000000000000 seller1
                                                                                    2.500000000000000000           2.500000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer1
                                                                                    0.000000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer2
                                                                                    0.000000000000000000           0.000000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                    7.500000000000000000           7.500000000000000000
 8 0x357dd5a228526d291be45f7c23af19cc3de44112        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xf327e604d17c3085872dc5c2760c99ff063a2166        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x4b90969d3d0cbb38439f6630d164ab97070cc752        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x16dffc53159cd63cbbf79d053c379ed2f2286fc2        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0xf53603348648c8d55be1c32741007ffe7f97feec        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
15 0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken
                                                                                    0.000000000000000000           0.000000000000000000
16 0x99ed8adcfa2c840b5b02db3005320c125b066bf9        0.000000000000000000           0.000000000000000000         500.000000000000000000 CoverToken
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                   10.000000000000000000          10.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------

PASS Close Optino & Cover - optino.close(7.5)
closeGroup1_1Tx status=0x1 Success gas=2000000 gasUsed=165976 costETH=0.0013444056 costUSD=0.264189144456 @ ETH/USD=196.51 gasPrice=8.1 gwei block=783 txIx=0 txId=0xb18cc139926f9ab06856b14a30e454a7ddf12daee5733486dc8a0dda7b94867a @ 1589597387 Sat, 16 May 2020 02:49:47 GMT

priceFeedContractAddress=PriceFeed 2:0x4b90
priceFeed.peek=0x0000000000000000000000000000000000000000000000001785d984fe498000,true
priceFeed.value=1.695 ETH/USD
priceFeed.hasValue=true
SetValue 0 #778 value=1.695 hasValue=true

priceFeedAdaptorContractAddress=PriceFeedAdaptor on PriceFeed1:0x16df
priceFeedAdaptor.sourceAddress=0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd
priceFeedAdaptor.spot=["190901000000000000000",true]

optinoFactoryContractAddress=OptinoFactory:0xf536
optinoFactory.owner/new=deployer:0xa11a/null:0x0000
optinoFactory.optinoTokenTemplate=OptinoToken Template:0xf327
optinoFactory.message/fee='v0.972-testnet-pre-release'/0.1%
optinoFactory.feedLength=2
optinoFactory.getFeedByIndex(0). ["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","Maker ETH/USD",["1","18","0"],"190901000000000000000",true,"255","1589597387"]
optinoFactory.getFeedByIndex(1). ["0x4b90969d3d0cbb38439f6630d164ab97070cc752","Maker MKR/ETH",["1","18","0"],"1695000000000000000",true,"255","1589597387"]
optinoFactory.pairLength=1
optinoToken.getPairByIndex(0)=["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
optinoFactory.getPairByIndex(0). pairKey=0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b, baseToken='WETH' 'Wrapped Ether (18 dp)':0x357d, quoteToken='USDx' 'USD x (18 dp)':0x2620, feed0=PriceFeed 1:0x50f9, feed1=null:0x0000, feedParameters=255,255,255,255,0,0
optinoFactory.seriesLength(0)=1
  optinoFactory.getSeriesByIndex(0, 0). seriesKey=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675, pairKey=0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b, callPut=1, expiry=1589597386, strike=200, bound=0, spot=0, timestamp=1589597384, optinoToken=0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab, coverToken=0x99ed8adcfa2c840b5b02db3005320c125b066bf9
    token: OptinoToken:0xf7ce
      .owner/new=OptinoFactory:0xf536/null:0x0000
      .details='zOPT0003000005' 'Vanilla Put Optino 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
      .totalSupply=2.5
      .seriesKey/seriesNumber=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675/3000005
      .isCover/optinoPair=false/CoverToken:0x99ed
      .collateralToken/decimals: 'USDx' 'USD x (18 dp)':0x2620/18
      .pairData: ["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["1","1589597386","200000000000000000000","0","0"],"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","0x99ed8adcfa2c840b5b02db3005320c125b066bf9"]
      .closedOrSettled=7.5
      .currentSpot/currentPayoff(1)=190.901/9.099
      .spot/payoff(1)=0/0
    token: CoverToken:0x99ed
      .owner/new=OptinoFactory:0xf536/null:0x0000
      .details='zCOV0003000005' 'Vanilla Put Cover 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
      .totalSupply=2.5
      .seriesKey/seriesNumber=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675/3000005
      .isCover/optinoPair=true/OptinoToken:0xf7ce
      .collateralToken/decimals: 'USDx' 'USD x (18 dp)':0x2620/18
      .pairData: ["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["1","1589597386","200000000000000000000","0","0"],"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","0x99ed8adcfa2c840b5b02db3005320c125b066bf9"]
      .closedOrSettled=7.5
      .currentSpot/currentPayoff(1)=190.901/190.901
      .spot/payoff(1)=0/0
      .Close 0 #783 optinoToken=OptinoToken:0xf7ce coverToken=CoverToken:0x99ed tokenOwner=seller1:0xa22a tokens=7.5 collateralRefunded=1500

token0ContractAddress='WETH' 'Wrapped Ether (18 dp)':0x357d
token0.owner/new=deployer:0xa11a/null:0x0000
token0.details='WETH' 'Wrapped Ether (18 dp)' 18 dp
token0.totalSupply=4000000

token1ContractAddress='USDx' 'USD x (18 dp)':0x2620
token1.owner/new=deployer:0xa11a/null:0x0000
token1.details='USDx' 'USD x (18 dp)' 18 dp
token1.totalSupply=4000000
token1.Transfer 0 #783 from=CoverToken:0x99ed to=seller1:0xa22a tokens=1500

token2ContractAddress=OptinoToken:0xf7ce
token2.owner/new=OptinoFactory:0xf536/null:0x0000
token2.details='zOPT0003000005' 'Vanilla Put Optino 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
token2.totalSupply=2.5
token2.Transfer 0 #783 from=seller1:0xa22a to=null:0x0000 tokens=7.5

token3ContractAddress=CoverToken:0x99ed
token3.owner/new=OptinoFactory:0xf536/null:0x0000
token3.details='zCOV0003000005' 'Vanilla Put Cover 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
token3.totalSupply=2.5
token3.Transfer 0 #783 from=seller1:0xa22a to=null:0x0000 tokens=7.5
```

<br />

### Put Optino Transfer And Settlement

* Seller transfers 1.25 Optino tokens to buyer1
* Seller transfers 1.25 Cover tokens to buyer2
* Seller settles remaining 1.25 Optino and Cover tokens after expiry
* Buyer1 settles 1.25 Optino tokens
* Buyer2 settles 1.25 Cover tokens

```
---------- Transfer, then settle Optino & Cover ----------
Waiting until 'optino.expiry()' at 1589597386+0s=Sat May 16 2020 12:49:47 GMT+1000 (AEST) now=Sat May 16 2020 12:49:48 GMT+1000 (AEST)
Waited until 'optino.expiry()' at 1589597386+0s=Sat May 16 2020 12:49:47 GMT+1000 (AEST) now=Sat May 16 2020 12:49:48 GMT+1000 (AEST)

 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                          zOPT0003000005                 zCOV0003000005
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.115872832800000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.000000000000000000           2.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.016593765300000000     1000000.000000000000000000      999748.000000000000000000 seller1
                                                                                    0.000000000000000000           0.000000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer1
                                                                                    1.250000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 buyer2
                                                                                    0.000000000000000000           1.250000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                    8.750000000000000000           8.750000000000000000
 8 0x357dd5a228526d291be45f7c23af19cc3de44112        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xf327e604d17c3085872dc5c2760c99ff063a2166        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x4b90969d3d0cbb38439f6630d164ab97070cc752        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x16dffc53159cd63cbbf79d053c379ed2f2286fc2        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0xf53603348648c8d55be1c32741007ffe7f97feec        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
15 0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken
                                                                                    0.000000000000000000           0.000000000000000000
16 0x99ed8adcfa2c840b5b02db3005320c125b066bf9        0.000000000000000000           0.000000000000000000         250.000000000000000000 CoverToken
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                   10.000000000000000000          10.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------

PASS Transfer, then settle Optino & Cover - seller1 -> optino.transfer(buyer1, 1.25)
transferThenSettleGroup1_1Tx status=0x1 Success gas=1000000 gasUsed=51726 costETH=0.0004189806 costUSD=0.082333877706 @ ETH/USD=196.51 gasPrice=8.1 gwei block=786 txIx=0 txId=0xa3d031767be849505372ebc993af58bf8d3f1690c4c71a63956b22f69e6bd83d @ 1589597390 Sat, 16 May 2020 02:49:50 GMT
PASS Transfer, then settle Optino & Cover - seller1 -> cover.transfer(buyer2, 1.25)
transferThenSettleGroup1_2Tx status=0x1 Success gas=1000000 gasUsed=51726 costETH=0.0004189806 costUSD=0.082333877706 @ ETH/USD=196.51 gasPrice=8.1 gwei block=786 txIx=1 txId=0xc42f3416f42b71bdf9fbc7bcf8cdc7ec62d5bd3b3a56234de22d2290fa77474a @ 1589597390 Sat, 16 May 2020 02:49:50 GMT
PASS Transfer, then settle Optino & Cover - seller1 -> optino.settle()
transferThenSettleGroup1_4Tx status=0x1 Success gas=2000000 gasUsed=229059 costETH=0.0018553779 costUSD=0.364600311129 @ ETH/USD=196.51 gasPrice=8.1 gwei block=788 txIx=0 txId=0x095f7bfcb9deddf336cc442584690fa0d78dfb33a3d3ca37c7ae34fa3f816a1f @ 1589597392 Sat, 16 May 2020 02:49:52 GMT

priceFeedContractAddress=PriceFeed 2:0x4b90
priceFeed.peek=0x0000000000000000000000000000000000000000000000001785d984fe498000,true
priceFeed.value=1.695 ETH/USD
priceFeed.hasValue=true

priceFeedAdaptorContractAddress=PriceFeedAdaptor on PriceFeed1:0x16df
priceFeedAdaptor.sourceAddress=0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd
priceFeedAdaptor.spot=["190901000000000000000",true]

optinoFactoryContractAddress=OptinoFactory:0xf536
optinoFactory.owner/new=deployer:0xa11a/null:0x0000
optinoFactory.optinoTokenTemplate=OptinoToken Template:0xf327
optinoFactory.message/fee='v0.972-testnet-pre-release'/0.1%
optinoFactory.feedLength=2
optinoFactory.getFeedByIndex(0). ["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","Maker ETH/USD",["1","18","0"],"190901000000000000000",true,"255","1589597392"]
optinoFactory.getFeedByIndex(1). ["0x4b90969d3d0cbb38439f6630d164ab97070cc752","Maker MKR/ETH",["1","18","0"],"1695000000000000000",true,"255","1589597392"]
optinoFactory.pairLength=1
optinoToken.getPairByIndex(0)=["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
optinoFactory.getPairByIndex(0). pairKey=0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b, baseToken='WETH' 'Wrapped Ether (18 dp)':0x357d, quoteToken='USDx' 'USD x (18 dp)':0x2620, feed0=PriceFeed 1:0x50f9, feed1=null:0x0000, feedParameters=255,255,255,255,0,0
optinoFactory.seriesLength(0)=1
  optinoFactory.getSeriesByIndex(0, 0). seriesKey=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675, pairKey=0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b, callPut=1, expiry=1589597386, strike=200, bound=0, spot=190.901, timestamp=1589597392, optinoToken=0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab, coverToken=0x99ed8adcfa2c840b5b02db3005320c125b066bf9
    token: OptinoToken:0xf7ce
      .owner/new=OptinoFactory:0xf536/null:0x0000
      .details='zOPT0003000005' 'Vanilla Put Optino 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
      .totalSupply=1.25
      .seriesKey/seriesNumber=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675/3000005
      .isCover/optinoPair=false/CoverToken:0x99ed
      .collateralToken/decimals: 'USDx' 'USD x (18 dp)':0x2620/18
      .pairData: ["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["1","1589597386","200000000000000000000","0","190901000000000000000"],"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","0x99ed8adcfa2c840b5b02db3005320c125b066bf9"]
      .closedOrSettled=8.75
      .currentSpot/currentPayoff(1)=190.901/9.099
      .spot/payoff(1)=190.901/9.099
    token: CoverToken:0x99ed
      .owner/new=OptinoFactory:0xf536/null:0x0000
      .details='zCOV0003000005' 'Vanilla Put Cover 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
      .totalSupply=1.25
      .seriesKey/seriesNumber=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675/3000005
      .isCover/optinoPair=true/OptinoToken:0xf7ce
      .collateralToken/decimals: 'USDx' 'USD x (18 dp)':0x2620/18
      .pairData: ["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["1","1589597386","200000000000000000000","0","190901000000000000000"],"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","0x99ed8adcfa2c840b5b02db3005320c125b066bf9"]
      .closedOrSettled=8.75
      .currentSpot/currentPayoff(1)=190.901/190.901
      .spot/payoff(1)=190.901/190.901
      .Payoff 0 #788 optinoOrCoverToken=OptinoToken:0xf7ce tokenOwner=seller1:0xa22a tokens=1.25 collateralPaid=11.37375
      .Payoff 1 #788 optinoOrCoverToken=CoverToken:0x99ed tokenOwner=seller1:0xa22a tokens=1.25 collateralPaid=238.62625
SeriesSpotUpdated 0 #788 {"seriesKey":"0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","spot":"190901000000000000000"}
LogInfo 0 #788 note=_getSeriesCurrentSpot A _feedDecimals0 addr=CoverToken:0x99ed number=18
LogInfo 1 #788 note=_getSeriesCurrentSpot A _feedType0 addr=CoverToken:0x99ed number=1
LogInfo 2 #788 note=getSeriesCurrentSpot A _spot0 addr=CoverToken:0x99ed number=190901000000000000000
LogInfo 3 #788 note=_getSeriesCurrentSpot C _currentSpot 1 feed addr=CoverToken:0x99ed number=190901000000000000000

token0ContractAddress='WETH' 'Wrapped Ether (18 dp)':0x357d
token0.owner/new=deployer:0xa11a/null:0x0000
token0.details='WETH' 'Wrapped Ether (18 dp)' 18 dp
token0.totalSupply=4000000

token1ContractAddress='USDx' 'USD x (18 dp)':0x2620
token1.owner/new=deployer:0xa11a/null:0x0000
token1.details='USDx' 'USD x (18 dp)' 18 dp
token1.totalSupply=4000000
token1.Transfer 0 #788 from=CoverToken:0x99ed to=seller1:0xa22a tokens=11.37375
token1.Transfer 1 #788 from=CoverToken:0x99ed to=seller1:0xa22a tokens=238.62625

token2ContractAddress=OptinoToken:0xf7ce
token2.owner/new=OptinoFactory:0xf536/null:0x0000
token2.details='zOPT0003000005' 'Vanilla Put Optino 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
token2.totalSupply=1.25
token2.Transfer 0 #786 from=seller1:0xa22a to=buyer1:0xa44a tokens=1.25
token2.Transfer 1 #788 from=seller1:0xa22a to=null:0x0000 tokens=1.25

token3ContractAddress=CoverToken:0x99ed
token3.owner/new=OptinoFactory:0xf536/null:0x0000
token3.details='zCOV0003000005' 'Vanilla Put Cover 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
token3.totalSupply=1.25
token3.Transfer 0 #786 from=seller1:0xa22a to=buyer2:0xa55a tokens=1.25
token3.Transfer 1 #788 from=seller1:0xa22a to=null:0x0000 tokens=1.25

 # Account                                             EtherBalanceChange                           WETH                           USDx Name
                                                                                          zOPT0003000005                 zCOV0003000005
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
 0 0xa00af22d07c87d96eeeb0ed583f8f6ac7812827e        0.117796923000000000           0.000000000000000000           0.000000000000000000 miner
                                                                                    0.000000000000000000           0.000000000000000000
 1 0xa11aae29840fbb5c86e6fd4cf809eba183aef433       -0.099279067500000000           0.000000000000000000           2.000000000000000000 deployer
                                                                                    0.000000000000000000           0.000000000000000000
 2 0xa22ab8a9d641ce77e06d98b7d7065d324d3d6976       -0.016593765300000000     1000000.000000000000000000      999748.000000000000000000 seller1
                                                                                    0.000000000000000000           0.000000000000000000
 3 0xa33a6c312d9ad0e0f2e95541beed0cc081621fd0        0.000000000000000000     1000000.000000000000000000     1000000.000000000000000000 seller2
                                                                                    0.000000000000000000           0.000000000000000000
 4 0xa44a08d3f6933c69212114bb66e2df1813651844       -0.001011414600000000     1000000.000000000000000000     1000011.373750000000000000 buyer1
                                                                                    0.000000000000000000           0.000000000000000000
 5 0xa55a151eb00fded1634d27d1127b4be4627079ea       -0.000912675600000000     1000000.000000000000000000     1000238.626250000000000000 buyer2
                                                                                    0.000000000000000000           0.000000000000000000
 6 0xa66a85ede0cbe03694aa9d9de0bb19c99ff55bd9        0.000000000000000000           0.000000000000000000           0.000000000000000000 uiFeeAccount
                                                                                    0.000000000000000000           0.000000000000000000
 7 0x0000000000000000000000000000000000000000        0.000000000000000000           0.000000000000000000           0.000000000000000000 null
                                                                                   10.000000000000000000          10.000000000000000000
 8 0x357dd5a228526d291be45f7c23af19cc3de44112        0.000000000000000000           0.000000000000000000           0.000000000000000000 'WETH' 'Wrapped Ether (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
 9 0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9        0.000000000000000000           0.000000000000000000           0.000000000000000000 'USDx' 'USD x (18 dp)'
                                                                                    0.000000000000000000           0.000000000000000000
10 0xf327e604d17c3085872dc5c2760c99ff063a2166        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken Template
                                                                                    0.000000000000000000           0.000000000000000000
11 0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 1
                                                                                    0.000000000000000000           0.000000000000000000
12 0x4b90969d3d0cbb38439f6630d164ab97070cc752        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeed 2
                                                                                    0.000000000000000000           0.000000000000000000
13 0x16dffc53159cd63cbbf79d053c379ed2f2286fc2        0.000000000000000000           0.000000000000000000           0.000000000000000000 PriceFeedAdaptor on PriceFeed1
                                                                                    0.000000000000000000           0.000000000000000000
14 0xf53603348648c8d55be1c32741007ffe7f97feec        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoFactory
                                                                                    0.000000000000000000           0.000000000000000000
15 0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab        0.000000000000000000           0.000000000000000000           0.000000000000000000 OptinoToken
                                                                                    0.000000000000000000           0.000000000000000000
16 0x99ed8adcfa2c840b5b02db3005320c125b066bf9        0.000000000000000000           0.000000000000000000           0.000000000000000000 CoverToken
                                                                                    0.000000000000000000           0.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------
                                                                              4000000.000000000000000000     4000000.000000000000000000 Total Token Balances
                                                                                   10.000000000000000000          10.000000000000000000
-- ------------------------------------------ --------------------------- ------------------------------ ------------------------------ ---------------------------

PASS Transfer, then settle Optino & Cover - buyer1 -> optino.settle()
transferThenSettleGroup1_5Tx status=0x1 Success gas=2000000 gasUsed=124866 costETH=0.0010114146 costUSD=0.198753083046 @ ETH/USD=196.51 gasPrice=8.1 gwei block=791 txIx=0 txId=0x7ab9a7b9fcac6eeed0a63afa432ab9958932fcb8a15be0c2fa05ee5e249b476e @ 1589597395 Sat, 16 May 2020 02:49:55 GMT
PASS Transfer, then settle Optino & Cover - buyer2 -> optino.settle()
transferThenSettleGroup1_6Tx status=0x1 Success gas=2000000 gasUsed=112676 costETH=0.0009126756 costUSD=0.179349882156 @ ETH/USD=196.51 gasPrice=8.1 gwei block=793 txIx=0 txId=0x4ddc574ef612d67eb71ec3205a1be5cad249f6150adfaeaa5318f1389549ce32 @ 1589597397 Sat, 16 May 2020 02:49:57 GMT

optinoFactoryContractAddress=OptinoFactory:0xf536
optinoFactory.owner/new=deployer:0xa11a/null:0x0000
optinoFactory.optinoTokenTemplate=OptinoToken Template:0xf327
optinoFactory.message/fee='v0.972-testnet-pre-release'/0.1%
optinoFactory.feedLength=2
optinoFactory.getFeedByIndex(0). ["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","Maker ETH/USD",["1","18","0"],"190901000000000000000",true,"255","1589597397"]
optinoFactory.getFeedByIndex(1). ["0x4b90969d3d0cbb38439f6630d164ab97070cc752","Maker MKR/ETH",["1","18","0"],"1695000000000000000",true,"255","1589597397"]
optinoFactory.pairLength=1
optinoToken.getPairByIndex(0)=["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
optinoFactory.getPairByIndex(0). pairKey=0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b, baseToken='WETH' 'Wrapped Ether (18 dp)':0x357d, quoteToken='USDx' 'USD x (18 dp)':0x2620, feed0=PriceFeed 1:0x50f9, feed1=null:0x0000, feedParameters=255,255,255,255,0,0
optinoFactory.seriesLength(0)=1
  optinoFactory.getSeriesByIndex(0, 0). seriesKey=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675, pairKey=0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b, callPut=1, expiry=1589597386, strike=200, bound=0, spot=190.901, timestamp=1589597392, optinoToken=0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab, coverToken=0x99ed8adcfa2c840b5b02db3005320c125b066bf9
    token: OptinoToken:0xf7ce
      .owner/new=OptinoFactory:0xf536/null:0x0000
      .details='zOPT0003000005' 'Vanilla Put Optino 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
      .totalSupply=0
      .seriesKey/seriesNumber=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675/3000005
      .isCover/optinoPair=false/CoverToken:0x99ed
      .collateralToken/decimals: 'USDx' 'USD x (18 dp)':0x2620/18
      .pairData: ["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["1","1589597386","200000000000000000000","0","190901000000000000000"],"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","0x99ed8adcfa2c840b5b02db3005320c125b066bf9"]
      .closedOrSettled=10
      .currentSpot/currentPayoff(1)=190.901/9.099
      .spot/payoff(1)=190.901/9.099
    token: CoverToken:0x99ed
      .owner/new=OptinoFactory:0xf536/null:0x0000
      .details='zCOV0003000005' 'Vanilla Put Cover 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
      .totalSupply=0
      .seriesKey/seriesNumber=0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675/3000005
      .isCover/optinoPair=true/OptinoToken:0xf7ce
      .collateralToken/decimals: 'USDx' 'USD x (18 dp)':0x2620/18
      .pairData: ["0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["0x357dd5a228526d291be45f7c23af19cc3de44112","0x26203d4b7ff4fcfc4b81eac171fe18e5536f23d9"],["0x50f9373af8fbe97174ca293ec9dce871bfa2f9cd","0x0000000000000000000000000000000000000000"],["255","255","255","255","0","0"]]
      .seriesData: ["0x865da0da315c03b1c7688f1c791e6ed40a97fe430adac7cfc21190a8980a2675","0xb0f791b1533423f721110689e7b3a246c94ddc12d444621793054ebfc4b65e3b",["1","1589597386","200000000000000000000","0","190901000000000000000"],"0xf7cef528f8db94aa2f4e170cbefe692e3bcb40ab","0x99ed8adcfa2c840b5b02db3005320c125b066bf9"]
      .closedOrSettled=10
      .currentSpot/currentPayoff(1)=190.901/190.901
      .spot/payoff(1)=190.901/190.901
      .Payoff 0 #791 optinoOrCoverToken=OptinoToken:0xf7ce tokenOwner=buyer1:0xa44a tokens=1.25 collateralPaid=11.37375
      .Payoff 1 #793 optinoOrCoverToken=CoverToken:0x99ed tokenOwner=buyer2:0xa55a tokens=1.25 collateralPaid=238.62625

token0ContractAddress='WETH' 'Wrapped Ether (18 dp)':0x357d
token0.owner/new=deployer:0xa11a/null:0x0000
token0.details='WETH' 'Wrapped Ether (18 dp)' 18 dp
token0.totalSupply=4000000

token1ContractAddress='USDx' 'USD x (18 dp)':0x2620
token1.owner/new=deployer:0xa11a/null:0x0000
token1.details='USDx' 'USD x (18 dp)' 18 dp
token1.totalSupply=4000000
token1.Transfer 0 #791 from=CoverToken:0x99ed to=buyer1:0xa44a tokens=11.37375
token1.Transfer 1 #793 from=CoverToken:0x99ed to=buyer2:0xa55a tokens=238.62625

token2ContractAddress=OptinoToken:0xf7ce
token2.owner/new=OptinoFactory:0xf536/null:0x0000
token2.details='zOPT0003000005' 'Vanilla Put Optino 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
token2.totalSupply=0
token2.Transfer 0 #791 from=buyer1:0xa44a to=null:0x0000 tokens=1.25

token3ContractAddress=CoverToken:0x99ed
token3.owner/new=OptinoFactory:0xf536/null:0x0000
token3.details='zCOV0003000005' 'Vanilla Put Cover 2020-05-16T02:49:46Z 200 Maker ETH/USD' 18 dp
token3.totalSupply=0
token3.Transfer 0 #793 from=buyer2:0xa55a to=null:0x0000 tokens=1.25
```
