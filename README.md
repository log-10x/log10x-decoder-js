# Log10x Decoder for JavaScript

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Decodes [Log10x compact log events](https://doc.log10x.com/run/transform/#compact) back to their original text.

## Installation

```bash
npm install github:log-10x/log10x-decoder-js
```

The package is an ES module. Use it from an `.mjs` file, or set `"type": "module"` in `package.json`.

## Usage

```javascript
import { createDecoder } from '@log10x/decoder';

const decoder = createDecoder({
  abc123: '$ service started in $ ms',
});

decoder.decode('~abc123,Accounting,42');
// Accounting service started in 42 ms
```

`createDecoder` takes the templates by hash. To decode one event without its hash, pass the template directly:

```javascript
import { decodeSingle } from '@log10x/decoder';

decodeSingle('Accounting,42', '$ service started in $ ms', { delimiter: ',' });
// Accounting service started in 42 ms
```

## Building from Source

```bash
npm install
npm test
```

## Documentation

- [Encoding and decoding](https://doc.log10x.com/run/transform/#compact)
- [Log10x documentation](https://doc.log10x.com)
- Java library and CLI: [log10x-decoder-java](https://github.com/log-10x/log10x-decoder-java)

## License

This repository is licensed under the [MIT License](LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. [Pricing](https://www.log10x.com/pricing)

## Contributing

Open a pull request against this repository.

## Support

- Open an issue on [GitHub](https://github.com/log-10x/log10x-decoder-js/issues)
- Contact the Log10x team at [support@log10x.com](mailto:support@log10x.com)
