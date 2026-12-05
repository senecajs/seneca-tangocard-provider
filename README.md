![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js](http://senecajs.org) plugin

# @seneca/tangocard-provider

[![npm version](https://img.shields.io/npm/v/@seneca/tangocard-provider.svg)](https://npmjs.com/package/@seneca/tangocard-provider)
[![build](https://github.com/senecajs/seneca-tangocard-provider/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/seneca-tangocard-provider/actions/workflows/build.yml)
[![Known Vulnerabilities](https://snyk.io/test/github/senecajs/seneca-tangocard-provider/badge.svg)](https://snyk.io/test/github/senecajs/seneca-tangocard-provider)
[![Coverage Status](https://coveralls.io/repos/github/senecajs/seneca-tangocard-provider/badge.svg?branch=main)](https://coveralls.io/github/senecajs/seneca-tangocard-provider?branch=main)
[![Maintainability](https://api.codeclimate.com/v1/badges/f76e83896b731bb5d609/maintainability)](https://codeclimate.com/github/senecajs/seneca-tangocard-provider/maintainability)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|


Provides access to the Tangocard API using the Seneca *provider*
convention. Tangocard API entities are represented as Seneca entities so
that they can be accessed using the Seneca entity API and messages.
See [@seneca/entity](https://github.com/senecajs/seneca-entity) and the [Seneca Data
Entities
Tutorial](https://senecajs.org/docs/tutorials/understanding-data-entities.html) for more details on the Seneca entity API.


## Install

Requires Seneca 4 and Node.js 24 or later.

```sh
$ npm install seneca@^4 @seneca/entity @seneca/provider @seneca/env @seneca/tangocard-provider
```



<!--START:options-->

## Quick Example

```js

// Setup - get the key values (<SECRET>) separately from a vault or
// environment variable.
const seneca = Seneca()
  .use('@seneca/entity')
  // Get API keys using the @seneca/env plugin
  .use('@seneca/env', {
    var: {
      $TANGOCARD_NAME: String,
      $TANGOCARD_KEY: String,
      $TANGOCARD_CUSTID: String,
      $TANGOCARD_ACCID: String,
    }
  })
  .use('@seneca/provider', {
    provider: {
      tangocard: {
        keys: {
          name: { value: '$TANGOCARD_NAME' },
          key: { value: '$TANGOCARD_KEY' },
          cust: { value: '$TANGOCARD_CUSTID' },
          acc: { value: '$TANGOCARD_ACCID' },
        }
      }
    }
  })
  .use('@seneca/tangocard-provider')

await seneca.ready()

// The brand catalog.
let brands = await seneca.entity('provider/tangocard/brand').list$()

// Order a reward; the customer and account come from the keys.
let order = await seneca.entity('provider/tangocard/order').data$({
  amount: 10,
  utid: '<reward-utid>',
  recipient: { email: 'alice@example.com', firstName: 'Alice', lastName: '' },
  sendEmail: true,
}).save$()

console.log('ORDER', order.referenceOrderID)

```

## More Examples

See [test/](test/) for more usage examples.

## Motivation

A [Seneca.js](http://senecajs.org) plugin.

## Support

If you're using this module and need help, you can:

- Post a [github issue](https://github.com/senecajs/seneca-tangocard-provider/issues)
- Tweet to [@senecajs](http://twitter.com/senecajs)
- Ask on the [Gitter](https://gitter.im/senecajs/seneca)

## API

### Options

* `debug` : boolean <i><small>false</small></i>


Set plugin options when loading with:
```js


seneca.use('TangocardProvider', { name: value, ... })


```


<small>Note: <code>foo.bar</code> in the list above means 
<code>{ foo: { bar: ... } }</code></small> 



<!--END:options-->

<!--START:action-list-->

### Action Patterns

* [role:entity,base:tangocard,cmd:load,name:repo,zone:provider](#-roleentitybasetangocardcmdloadnamerepozoneprovider-)
* [role:entity,base:tangocard,cmd:save,name:repo,zone:provider](#-roleentitybasetangocardcmdsavenamerepozoneprovider-)
* [sys:provider,get:info,provider:tangocard](#-sysprovidergetinfoprovidertangocard-)


<!--END:action-list-->

<!--START:action-desc-->

### Action Descriptions

### &laquo; `role:entity,base:tangocard,cmd:load,name:repo,zone:provider` &raquo;

Load Tangocard repository data into an entity.



----------
### &laquo; `role:entity,base:tangocard,cmd:save,name:repo,zone:provider` &raquo;

Update Tangocard repository data from an entity.



----------
### &laquo; `sys:provider,get:info,provider:tangocard` &raquo;

Get information about the provider.



----------


<!--END:action-desc-->

## Contributing

The [Senecajs org](https://github.com/senecajs/) encourages open participation. If you feel you can help in any way, be it with documentation, examples, extra testing, or new features please get in touch.

### Running tests

The tests run on the Node.js test runner (`node:test`) with
`node:assert/strict`, on Node.js 24 or later (`.nvmrc` selects 24):

```sh
npm install
npm test
```

The tests are TypeScript. `npm test` compiles them with `src/` into
`dist-test/` with `tsc -p test`, runs them and prints a coverage report
of `src/`. Run the tests whose names match a pattern with
`TEST_PATTERN='happy' npm run test-some`.

## Background

Part of the [Senecajs org](https://github.com/senecajs/).
