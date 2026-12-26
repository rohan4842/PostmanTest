# PostmanTest — API Testing with Postman & Newman

API tests for the public [JSONPlaceholder](https://jsonplaceholder.typicode.com/) REST API, written as a Postman collection and run from the command line with [Newman](https://github.com/postmanlabs/newman).

## What's inside

| File | Purpose |
|------|---------|
| `jsonplaceholder.postman_collection.json` | Postman collection with the API requests and test scripts |
| `TestEnv.postman_environment.json` | Environment file (defines the `url` variable) |
| `reports/` | JUnit XML reports from previous runs |

## Prerequisites
- Node.js 18+

## Run the tests

```bash
npm install
npm test
```

Generate a JUnit XML report (for CI tools like Jenkins):

```bash
npm run test:report
```

You can also import the collection and environment files into the Postman app and run them with the Collection Runner.
