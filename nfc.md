## [node-nfc](https://www.npmjs.com/package/nfc)

node-nfc is a npm package under nfc. It is a wrapper for libnfc which is the system level library I installed to get my pn532 sensor on my pi working. The node wrapper doesn't yet  writing. At the time of writing the latest is v0.3.3 and it is MIT licensed.

A nice feature addition would be to put in a PR with any code that adds the writing compatibility so that the application can properly set, and read tags. This would give users the ability to both write and read in the same client reducing the chances that they will run into issues with mismatched dictionaries. 