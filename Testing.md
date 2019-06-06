# Contract Testing [DRAFT]

A contract is only useful if both the consumers and provider adhere to it.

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

1. A reasonable assumption must be made that the provider uses the same serializeration format for any response status code returned.
1. Consumers must trust that the provider service has implemented its business logic correctly.

<!-- The following article from the folks over at the Pact Foundation describe the depth of contract testing very well: [Pact Foundation - Contract Tests vs Functional Tests](https://docs.pact.io/best_practices/consumer/contract_tests_not_functional_tests). The examples provided use the PACT specification, however the same basic principles of contract testing are applicable to Spot contract testing too. -->

## Testing Strategy

Diagram to illustrate how a test runner works

Tests must run in isolation. Why?

- POST state/initialize (before each)
- POST state/setup \*n (before)
- Request under test
- POST state/teardown (after each)

### Provider States

Anatomy of a provider state

## How to write tests cases

Test cases provide the necessary information for the Spot test runner to execute tests against the provider.
A test case can be defined as a `@test` annotated method that has three properties - `states`, `request` and `response`.

### States

It's a collection of state objects. Each state object consists of a `name` property and a `params` object. `name` should be unique and describe what state is being set up.
The `params` object is used to provide extra data for a state. For example, to ensure a user exists with the id 123:

```ts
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
response: {
  status: 200
}
```

 A not authorized error:

```ts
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
  { 
    allowInvalidRequest: true // tells the Spot test runner to skip contract validation
  })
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
@endpoint({ method: "GET", path: "funding_source/"})
class GetFundingSources {
  @request
  request(
    @headers
    headers: {
      authToken: string
    },
    @queryParams
    queryParams: {
      amount: Integer
    }
  ) {}

  @response({status: 200}) 
  response(@body body: Response) {}

  @response({status: 400})
  badRequestResponse(@body body: BadRequestError) {

  @response({status: 401}) 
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
    { 
      allowInvalidRequest: true
    })
  notAuthorizedTest() {}
}
```

## How to run tests

### Configuration

### Test Commands

- Running all tests
- Running individual tests

### Debugging

Debugging flag

## Setting up a provider for testing
