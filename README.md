# node-playground

NodeJS POCs and playground.

Each folder is a self-contained proof of concept. Clone the repo and run whichever one you want to try.

## POCs

| POC | Path | Description | How to run |
| --- | --- | --- | --- |
| Hello World | [`learning-node/01-hello-world`](learning-node/01-hello-world) | Minimal HTTP server built with the `http` core module, serving a plain-text response on port 8124. | `node learning-node/01-hello-world/hello-world.js` |
| Tunned Hello World | [`learning-node/02-tunned-hello-world`](learning-node/02-tunned-hello-world) | HTTP server that routes by URL path, using `url` to parse the request and `fs` to serve a PNG image on `/burningbird`. | `node learning-node/02-tunned-hello-world/hello.js` |
| JWT Parser | [`jwt-parser`](jwt-parser) | Verifies a signed JWT with [`jsonwebtoken`](https://github.com/auth0/node-jsonwebtoken). Edit `index.js` to set your own token and secret. | `cd jwt-parser && npm install && npm start` |

## Requirements

- Node.js (the POCs use only core modules, except `jwt-parser`, which has its own `package.json`)
- npm, for the POCs that declare dependencies

## License

[MIT](LICENSE)
