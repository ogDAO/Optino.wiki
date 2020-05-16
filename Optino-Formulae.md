# Optino Formulae
WIP


### Vanilla Call Optino Payoff Formula

```javascript
payoffInQuoteToken = max(0, spot - strike)
payoffInBaseToken = payoffInQuoteToken / (spot / 10^rateDecimals)
```

<br />

### Vanilla Call Optino Collateral Payoff Formula

```javascript
payoffInQuoteToken = spot - max(0, spot - strike)
payoffInBaseToken = payoffInQuoteToken / (spot / 10^rateDecimals)
```

<br />

### Vanilla Put Optino Payoff Formula

```javascript
payoffInQuoteToken = max(0, strike - spot)
payoffInBaseToken = payoffInQuoteToken / (spot / 10^rateDecimals)
```

<br />

### Vanilla Put Optino Collateral Payoff Formula

```javascript
payoffInQuoteToken = strike - max(0, strike - spot)
payoffInBaseToken = payoffInQuoteToken / (spot / 10^rateDecimals)
```

<br />
