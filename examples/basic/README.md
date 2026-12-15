## Basic usage of `dukascopy-node`

There are three basic output formats: `array`, `json` and `csv`

### Compare the saved daily bars in a browser

Copy [index.html](index.html), `basic-json.output.json` and `basic-array.output.json`
into an empty directory outside the checkout. With Node.js 22.12+ run the following there.

```sh
npm init -y
npm install vite@6 https://github.com/OpenByteInc/dinger-charts/releases/download/v0.1.0/dinger-charts-0.1.0.tgz
npx vite
```

Open the local URL in a WebGL 2 browser. Switch formats to check that both give
the same EUR/USD bars and UTC gaps. The array order is timestamp (milliseconds),
open, high, low, close and volume. The example preserves gaps in the source data.
Dinger Charts estimates volume at price from each daily range.

### [basic-array.js](https://github.com/Leo4815162342/dukascopy-node/blob/master/examples/basic/basic-array.js)

```javascript
const { getHistoricalRates } = require('dukascopy-node');

(async () => {
  try {
    const data = await getHistoricalRates({
      instrument: 'eurusd',
      dates: {
        from: new Date('2021-02-01'),
        to: new Date('2021-03-01')
      },
      timeframe: 'd1',
      format: 'array'
    });

    console.log(data);
  } catch (error) {
    console.log('error', error);
  }
})();
```

or via CLI:

```bash
npx dukascopy-node -i eurusd -from 2021-02-01 -to 2021-03-01 -t d1 -f array
```

Output shape:

```json
[
  [ 1612137600000, 1.21225, 1.21363, 1.2056, 1.20676, 165569.8187 ],
  [ 1612224000000, 1.20676, 1.20877, 1.20115, 1.20365, 147916.4607 ],
  [ 1612310400000, 1.20365, 1.205, 1.2004, 1.20412, 119397.1138 ],
]
```

Full example output: [basic-array.output.json](https://github.com/Leo4815162342/dukascopy-node/blob/master/examples/basic/basic-array.output.json)

---

### [basic-json.js](https://github.com/Leo4815162342/dukascopy-node/blob/master/examples/basic/basic-json.js)

```javascript
const { getHistoricalRates } = require('dukascopy-node');

(async () => {
  try {
    const data = await getHistoricalRates({
      instrument: 'eurusd',
      dates: {
        from: new Date('2021-02-01'),
        to: new Date('2021-03-01')
      },
      timeframe: 'd1',
      format: 'json'
    });

    console.log(data);
  } catch (error) {
    console.log('error', error);
  }
})();
```

or via CLI:

```bash
npx dukascopy-node -i eurusd -from 2021-02-01 -to 2021-03-01 -t d1 -f json
```

Output shape:

```json
[
  {
    "timestamp": 1612137600000,
    "open": 1.21225,
    "high": 1.21363,
    "low": 1.2056,
    "close": 1.20676,
    "volume": 165569.8187
  },
]
```

Full example output: [basic-json.output.json](https://github.com/Leo4815162342/dukascopy-node/blob/master/examples/basic/basic-json.output.json)

---


### [basic-csv.js](https://github.com/Leo4815162342/dukascopy-node/blob/master/examples/basic/basic-csv.js)

```javascript
const { getHistoricalRates } = require('dukascopy-node');

(async () => {
  try {
    const data = await getHistoricalRates({
      instrument: 'eurusd',
      dates: {
        from: new Date('2021-02-01'),
        to: new Date('2021-03-01')
      },
      timeframe: 'd1',
      format: 'csv'
    });

    console.log(data);
  } catch (error) {
    console.log('error', error);
  }
})();
```

or via CLI:

```bash
npx dukascopy-node -i eurusd -from 2021-02-01 -to 2021-03-01 -t d1 -f csv
```

Output shape:

```
timestamp,open,high,low,close,volume
1612137600000,1.21225,1.21363,1.2056,1.20676,165569.8187
1612224000000,1.20676,1.20877,1.20115,1.20365,147916.4607
1612310400000,1.20365,1.205,1.2004,1.20412,119397.1138
...
```

Full example output: [basic-csv.output.csv](https://github.com/Leo4815162342/dukascopy-node/blob/master/examples/basic/basic-csv.output.csv)


