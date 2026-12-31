# node-config-reloadable

[![Build and Test](https://github.com/sjinks/node-config-reloadable/actions/workflows/build.yml/badge.svg)](https://github.com/sjinks/node-config-reloadable/actions/workflows/build.yml)
[![npm version](https://img.shields.io/npm/v/config-reloadable.svg)](https://www.npmjs.com/package/config-reloadable)

Reloadable version of [lorenwest/node-config](https://github.com/lorenwest/node-config)

# Install

```sh
npm install --save config-reloadable
```

# Why?

It looks like there is no [official support](https://github.com/lorenwest/node-config/issues/34) for reloading configuration files;
instead, the author suggest a [workaround](https://github.com/lorenwest/node-config/issues/34#issuecomment-9039129), which, unfortunately,
does not always work (for example, if your configuration files are `*.js`).

`config-reloadable` forces `node-config` to reload configuration files by clearing the [require cache](https://nodejs.org/api/modules.html#modules_require_cache)
for both `node-config` itself and all configuration files that have been loaded.

# Example

```js
const config = require('config-reloadable');

console.log(config().something);

// Now change that `something`

config.reloadConfigs();

console.log(config().something);

// Displayed values should differ
```

Instead of `config.reloadConfigs()` it is possible to use `config(true)` (it is less intuitive but makes the code less verbose).

Reload configuration files on `SIGHUP`:

```js
const config = require('config-reloadable');

let conf = config();

process.on('SIGHUP', function () {
  conf = config.reloadConfigs();
});
```

## Testing with Jest

Jest keeps its own module registry. Deleting entries from `require.cache`
in `reloadConfigs()` may leave a JavaScript config file cached in a Jest
test. To read a fresh value without resetting other modules in your test,
use [`jest.isolateModules`](https://jestjs.io/docs/jest-object#jestisolatemodulesfn)
around each load. Read the value inside the callback.

For example, use this `config/default.js` and an empty object (`{}`) in
`config/test.json` for the test environment:

```js
module.exports = { label: process.env.CONFIG_LABEL };
```

Then in your Jest test:

```js
function readLabel() {
  let label;
  jest.isolateModules(() => {
    const config = require('config-reloadable');
    label = config().get('label');
  });
  return label;
}

test('reads the current label on each load', () => {
  const previous = process.env.CONFIG_LABEL;
  try {
    process.env.CONFIG_LABEL = 'before';
    expect(readLabel()).toBe('before');
    process.env.CONFIG_LABEL = 'after';
    expect(readLabel()).toBe('after');
  } finally {
    if (previous === undefined) {
      delete process.env.CONFIG_LABEL;
    } else {
      process.env.CONFIG_LABEL = previous;
    }
  }
});
```

This tests how your code reads different configurations. To test the
Node.js cache eviction itself, run the reload scenario in a separate
Node.js process, outside Jest's module loader.
