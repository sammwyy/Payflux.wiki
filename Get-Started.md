We can install the library using NPM or YARN.

```bash
npm install payflux
# OR
yarn add payflux
```
Then we can import it and instantiate the object passing its configuration object
```javascript
// Javascript:
const Payflux = require ("payflux");
const payflux = new Payflux ({});

// EcmaScript / TypeScript
import Payflux from "payflux";
const payflux = new Payflux ({});
```