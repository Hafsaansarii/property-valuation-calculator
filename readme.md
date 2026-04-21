# property-valuation-calculator

A React tool that estimates property value using real formulas. Cap rate, 
rental yield, price per square foot. No fluff, no signup required. 
Just plug in the numbers and get an answer.

## What it calculates

- Gross rental yield
- Net rental yield
- Cap rate
- Price per square foot
- Estimated market value based on comparables

## Why this exists

Most valuation tools are locked behind paywalls or buried inside bloated 
platforms. This one is free, open source, and embeddable. Use it as a 
standalone app or drop it into your own project.

## Getting started

### Requirements

- Node.js 16+
- npm or yarn

### Install

git clone https://github.com/hafsaansarii/property-valuation-calculator
cd property-valuation-calculator
npm install
npm start

Opens at http://localhost:3000

### Build for production

npm run build

## Embed it

Import the calculator component directly into your React app:

import PropertyCalculator from './components/PropertyCalculator'

function App() {
  return <PropertyCalculator />
}

## Formulas used

Gross Rental Yield = (Annual Rent / Property Price) x 100
Cap Rate = Net Operating Income / Current Market Value
Price Per Sqft = Total Price / Total Area in Sqft

## Contributing

Found a formula that's off? Open an issue or submit a PR. 
Accuracy matters here.

## License

MIT
