# API Versions

API is versioned. To send the correct request it should contain the header with the version number.

- currently, the only version is 0.9
- The header is called: `Api-Version`
- in case the `Api-Version` header does not exist the backend assumes 0.9 and returns the response
- in case `Api-Version` will contain the wrong version number the 400 error code is returned with the following message:

`{`
    `"error": {`
        `"code": "UnsupportedApiVersion",`
        `"message": "The HTTP resource that matches the request URI 'https://localhost:9999/api/Tile/GetTiles' does not support the API version '0.91'."`
    `}`
`}`

- each response in the system contains a new header: `api-supported-versions` while contains comma-separated API versions:
`api-supported-versions: 1.1, 1.2`
  