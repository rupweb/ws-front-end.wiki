## Build and run

ws-front-end sends and receives aeron generated binary messages over the websocket using JS encoders and decoders derived from the Java encoders and decoders.

### Install dependencies
`npm install`

### Build the React project
`npm run build`

### Start the project
`npm start`

## Login

The test login is `test/test1234`

The login uses the aws-exports.js file and the .env.development to authenticate with AWS cognito.

## Aeron tests

You can test aeron encoding and decoding by using

`G:\WS\ws-front-end\frontend> node tests/aeron/encodeQuoteRequestTest.mjs`

`G:\WS\ws-front-end\frontend> node tests/aeron/encodeDealRequestTest.mjs`
