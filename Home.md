Welcome to the ETFfect wiki!

# Asset Allocation

```javascript
const assetAllocation = {
  robfolio_1: {
    name: "RobFolio 1",
    assetClasses: ASSET_CLASS_1
  },
  robfolio_2: {
    name: "RobFolio 2",
    assetClasses: ASSET_CLASS_2
  },
  robfolio_3: {
    name: "RobFolio 3",
    assetClasses: ASSET_CLASS_3
  },
  robfolio_4: {
    name: "RobFolio 4",
    assetClasses: ASSET_CLASS_4
  },
  robfolio_5: {
    name: "RobFolio 5",
    assetClasses: ASSET_CLASS_5
  }
};

const ASSET_CLASS_1 =  {
  bonds: {
    weight: 80,
    funds: [{ isin: "LU0444605645", name: "", weight: 80 }]
  },
  stocks: {
    weight: 20,
    funds: [
      { isin: "LU0392494562", name: "ComStage MSCI World TRN UCITS ETF" , weight: 10 },
      { isin: "LU0635178014", name: "ComStage MSCI Emerging Markets TRN UCITS ETF" , weight: 10 }
    ]
  },
};
const ASSET_CLASS_2 =  {bonds: 50, stocks: 50 };
const ASSET_CLASS_3 =  {bonds: 40, stocks: 50, commodities: 10 };
const ASSET_CLASS_4 =  {bonds: 20, stocks: 70, commodities: 10 };
const ASSET_CLASS_5 =  {bonds: 20, stocks: 80 };
```