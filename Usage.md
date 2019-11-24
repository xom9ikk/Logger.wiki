## 🔥 Usage

### 💪 Basic logger
```js
const logger = require('@xom9ik/logger');

logger.server.info('Server has been started');
logger.database.trace('MongoDB connection established');
logger.client.error('Connection to wss://server.com/ refused');
logger.client.debug(`User data for ${id}:`, data);
```

### ⚙️ Custom logger

It is possible to set your scopes and levels, the choice of custom colors.
To do this, pass 3 optional parameters to the `setup` method. `loggerConfig`,` activeLogs`, `options`
```js
const logger = require('@xom9ik/logger');

logger.setup(loggerConfig, [activeLogs, options]);
```

### Setup params

#### loggerConfig
Represents an object, with fields, which is an object for representing a scope.
The field scope includes `color` and` levels`.
`color` - is the color for the scope.
`levels` - an object for representing levels, where the value is the color for the level.

### activeLogs
Represents an object, with scope fields and an array for levels (if any). When configuring a logger without levels, the value `true` is used.

### options
- `reverseOrder` - Changes the output order for scope and level. The default is `false`.
- `timestamp` - Time display in the format `1970/00/00 01:01:01.001`. The default is `true`.
- `spaceSymbol` - A symbol that separates scope and level. The default is `space`.
