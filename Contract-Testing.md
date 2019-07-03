# Spot Contract Testing

**_Many of the concepts and examples presented here have been directly sourced and/or repurposed from the articles found here: [Pact Foundation](https://docs.pact.io/)_**

1. [Overview](#overview)
1. [Contract Tests vs Functional Tests](#contract-tests-vs-functional-tests)
   - [Case Study](#case-study)
   - [Best Practice](#best-practice)
1. [Spot Test Runner](#spot-test-runner)
1. [How to write test cases](#how-to-write-test-cases)
   - [States](#states)
   - [Response](#response)
   - [Request](#request)
1. [How to run tests](#how-to-run-tests)
   - [Configuration](#configuration)
   - [Test Commands](#test-commands)
   - [Debugging](#debugging)

## Overview

A contract is only useful if we can verify that both the consumers and provider adhere to it.

**Consumers**

The consumers of a contract are clients that rely on the contract. Spot contracts are hand written, so clients should rely on a client SDK generated from the contract to ensure conformance. The consumers of a Spot contract are effectively the code generation utilities that use the contract. Pragmatically speaking, consumers are conformant as long as the Spot contract itself is valid.

**Provider**

The provider service of a Spot contract must be tested to ensure conformance to the contract. This ensures a provider service can confidently release without breaking any reliant client applications. The following sections will detail how Spot contracts can be tested.

_Backwards Compatibility_: Contract testing also enables services to confidently remain backwards compatible. See [Backwards Compatibility](Backwards-Compatibility).

## Contract Tests vs Functional Tests

The goal of contract testing is to verify that the shape of data returned by a provider meets consumer expectations. Contract tests help to identify:

- potential bugs in consumer applications
- misunderstandings about provider endpoints or responses

The confidence gained from contract tests allows a consumer application to gracefully handle any response returned by the provider service.

With this in mind, contract tests should focus on _how_ a provider responds, not _why_ it responds a certain way. Functional testing of complex business logic should be left to the provider to test.

**Assumptions**

1. A reasonable assumption must be made that the provider uses the same serializeration format for a response status code returned by a given endpoint.
1. Consumers must trust that the provider service has implemented its business logic correctly.

### Case Study

Consider a _User Service_ that allows clients register users. A happy path test case may look like:

```
POST /users
{
  username: "johnsmith",
  email: "johnsmith@user.com",
  firstName: "John",
  lastName: "Smith"
}

Expect: response.status === 201
```

To avoid a misunderstanding of how the provider behaves, we must also test other response codes. A typical failure test case may look like:

```
POST /users
{
  username: "",
  email: "johnsmith@user.com",
  firstName: "John",
  lastName: "Smith"
}

Expect: response.status === 400
Expect: response.body === { error: String }
```

The provider team have now indicated that the `username` must not exceed 20 characters in length. At this point it may become very tempting to add a new test case:

```
POST /users
{
  username: "username_with_21_char",
  ...
}

Expect: response.status === 400
Expect: response.body === { error: String }
```

We are now in the realm of functional testing. The test case is testing that the _User Service_ has implemented its validation rules correctly. These tests should be covered in the _User Service_'s codebase.

**But why?**

Let's compare the expectations between the two failure cases:

```
Expect: response.status === 400
Expect: response.body === { error: String }
```

```
Expect: response.status === 400
Expect: response.body === { error: String }
```

They are identical! The consumer application will react to both in the same way. We don't really care about the individual business rules, we care about how the _User Service_ responds when something goes wrong.

**But more testing is good right?**

Consider now the scenario where the business rules change. The provider service has now increased the maximum allowed length for the `username` to 25 characters. Now the test case fails:

```
POST /users
{
  username: "usernamewith_21_chars",
  ...
}

Expect: response.status === 400
Expect: response.body === { error: String }

Received: response.status === 201
```

Consumer applications should be relatively unaffected by such a change as the contract has not changed. However the provider service will cause the contract tests to fail by loosening validation rules.

### Best Practice

- For happy path test cases, construct requests which are unlikely to ever cause errors
- For failure test cases, construct requests that break some rule that is likely to never change
- Provide one good test case for every response code

## Spot Test Runner

The Spot contract testing strategy is inspired by [Pact Contract Testing](https://docs.pact.io/how_pact_works).

[[/images/spot_contract_test_runner.svg|Spot Test Runner]]

Given the following contract and test case, the test runner will execute the following steps:

`yarn spot test api.ts -u http://companyservice`

- `POST http://companyservice/state/initialize`
  - This initial request allows the provider a chance to setup any baseline data required for it to function.
  - It is expected that the provider return a `200` status code response to indicate successful processing.
- `POST http://companyservice/state/setup { "name": "a company exists", "params": { "id": "apple" } }`
  - This is dictated by the test case `states` property and may be performed multiple times if more than one state is defined. The states define the state that the provider must be in for the current test case to succeed.
  - It is expected that the provider return a `200` status code response to indicate successful processing.
- `GET http://companyservice/companies/apple`
  - This is the request under test.
- The test runner compares the response from the request under test with the expected response shape (including HTTP status, headers and body) and outputs the result.
- `POST http://companyservice/state/teardown`
  - This final request allows the provider a chance to reset all of its state and data after a test is performed.
  - It is expected that the provider return a `200` status code response to indicate successful processing.

```ts
@endpoint({
  method: "GET",
  path: "/companies/:id"
})
class GetCompany {
  @request
  request(@pathParams pathParams: { id: String }) {}

  @response({ status: 200 })
  successResponse(
    @headers
    headers: {
      "My-Response-Header": String;
    },
    @body body: CompanyBody
  ) {}

  @test({
    states: [{ name: "a company exists", params: { id: "apple" } }]
    request: {
      pathParams: {
        id: "apple"
      }
    },
    response: {
      status: 200
    }
  })
  successTest() {}
}

interface CompanyBody {
  name: String;
}
```

## How to write test cases

Test cases provide the necessary information for the Spot test runner to execute tests against the provider.
A test case can be defined as a `@test` annotated method that has three properties: `states`, `request` and `response`.

### States

It's a collection of state objects. Each state object consists of a `name` property and a `params` object. `name` should be unique and describe what state is being set up.
The `params` object is used to provide extra data for a state. For example, to ensure a user exists with the id 123:

```ts
...
states: [
  {
    name: "a user exists",
    params: {
      id: 123
    }
  }
]
```

The state objects will be processed in the specified order. That way you can chain state objects to build a more compex state, for example:

```ts
...
states: [
  {
    name: "a user exists",
    params: {
      id: 123
    }
  },
  {
    name: "an auth session exists",
    params: {
      auth_token: "token",
      user_id: 123
    }
  },
  {
    name: "a booking exists",
    params: {
      id: "abc",
      poster_id: 123
    }
  }
]
```

It is the responsibility of the provider to ensure the states are set up correctly.

### Response

Specify a status code that corresponds with a particular response definition. If you are testing a successful response:

```ts
...
response: {
  status: 200
}
```

A not authorized error:

```ts
...
response: {
  status: 401
}
```

### Request

This object provides request parameters that will be sent to the provider during the test run.
If you are writing a happy-path scenario the request will always conform to the contract. Certain failure scenarios, however,
might only be triggered by sending a contractually invalid request.

#### Contractually invalid request to trigger an error

To do this use the option `allowInvalidRequest: true` in the `@test` annotation.
For example, to test a `401` status code:

```ts
@test({
  // violating the contract by not including auth token header
  request: {
    queryParams: {
      amount: 999
    }
  },
  response: {
    status: 401
  }
},
{ allowInvalidRequest: true }) // tells the Spot test runner to skip request validation
notAuthorizedTest() {}
```

#### Contractually valid request to trigger an error

In this case, try to choose values which are likely to remain invalid in the future, for example:

```ts
@test({
  request: {
    headers: {
      authToken: 'secret'
    },
    queryParams: {
      amount: -999 // negative amount is definitely not allowed
    }
  },
  response: {
    status: 400
  }
})
badRequestTest() {}
```

Avoid this approach unless the first approach is not possible to trigger the desired error.

#### A complete example of a contract with test cases

```ts
@endpoint({ method: "GET", path: "/funding_source" })
class GetFundingSources {
  @request
  request(
    @headers
    headers: {
      authToken: String
    },
    @queryParams
    queryParams: {
      amount: Integer
    }
  ) {}

  @response({ status: 200 })
  response(@body body: Response) {}

  @response({ status: 400 })
  badRequestResponse(@body body: BadRequestError) {

  @response({ status: 401 })
  notAuthorizedResponse(@body body: NotAuthorizedError) {

  @test({
    states: [
      {
        name: 'an auth session exists',
        params: {
          authentication_token: 'secret'
        }
      }
    ],
    request: {
      headers: {
        authToken: 'secret'
      },
      queryParams: {
        amount: 999
      }
    },
    response: {
      status: 200
    }
  })
  successResponseTest() {}

  @test({
    request: {
      headers: {
        authToken: 'secret'
      },
      queryParams: {
        amount: -999
      }
    },
    response: {
      status: 400
    }
  })
  badRequestTest() {}

  @test({
    request: {
      queryParams: {
        amount: 999
      }
    },
    response: {
      status: 401
    }
  },
  { allowInvalidRequest: true })
  notAuthorizedTest() {}
}
```

## How to run tests

### Configuration

The test runner command requires a base URL to be configured via the `-u` option:

```sh
yarn spot test api.ts -u http://mybaseurl
```

The state change routes will default to:

- `{BASE_URL}/state/initialize`
- `{BASE_URL}/state/setup`
- `{BASE_URL}/state/teardown`

The state change routes can be customised via the `-s` option:

```sh
yarn spot test api.ts -u http://mybaseurl -s http://someotherurl/somepath
```

This will configure the state change routes to:

- `http://someotherurl/somepath/initialize`
- `http://someotherurl/somepath/setup`
- `http://someotherurl/somepath/teardown`

### Test Commands

To run all tests from a contract:

```sh
yarn spot test api.ts -u http://mybaseurl
```

To run an individual test:

```sh
yarn spot test api.ts -u http://mybaseurl -t GetCompany:successTest
```

### Debugging

To enable debug logs:

```sh
yarn spot test api.ts -u http://mybaseurl --debug
```
