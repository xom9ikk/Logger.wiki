## 🧭 Examples
### `loggerConfig`
```js
const loggerConfig = {
  server: {
    color: palettes.flat.turquoise,
  },
  mongodb: {
    color: palettes.flat.emerald,
    levels: {
      info: palettes.flat.peterRiver,
      warning: palettes.flat.amethyst,
      error: palettes.flat.wetAsphalt,
    },
  },
  grpc: {
    color: palettes.flat.greenSea,
    levels: {
      data: palettes.flat.nephritis,
      systemInfo: palettes.flat.belizeHole,
    },
  },
  beautifulScope: {
    color: palettes.flat.wisteria,
    levels: {
      yourCustomLogLevel: "#f7ea98",
      second: palettes.flat.mightBlue,
      third: "#9e4267",
      fourth: "#736408",
    },
  },
};
```

### `activeLogs`
```js
const activeLogs = {
    server: true,
    client: ['info', 'warning', 'error'],
    database: ['warning'],
    beautifulScope: ['yourCustomLogLevel', 'fourth'],
};
```


### `options`
```js
const options = {
    reverseOrder: false,
    timestamp: true,
    spaceSymbol: ' - ',
};
```

### Output
```js
logger.beautifulScope.yourCustomLogLevel('Please, output this log message');
// 1970/00/00 01:01:01.001 [BEAUTIFULSCOPE] - [YOURCUSTOMLOGLEVEL] Please, output this log message

logger.server('This scope has no levels');
// 1970/00/00 01:01:01.001 [SERVER] This scope has no levels

logger.beautifulScope.second('This level is not activated, messages will not be displayed');
```