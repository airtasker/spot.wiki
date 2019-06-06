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
];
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
];
```

It is the responsibility of the provider to ensure the states are set up correctly.

### Request

#### Sending a contractually invalid request

when trying to trigger "error" responses, you may need to send an invalid request. To do this use the option `allowInvalidRequest: true` in the `@test` annotation. Be careful to choose request attributes that are extremely likely to remain invalid in the future. For example:

Example

#### Sending a contractually valid request

Avoid this approach unless the first approach is not possible to trigger the desired error, you will need to send a valid request. In this case, try to choose values which are likely to remain invalid into the future.

Example

### Response

```ts
response: {
  status: 200;
}
```

A complete test case example:

```ts
@test({
  states: [
    {
      name: "a user exists",
      params: {
        id: 123
      }
    }
  ],
  request: {
    pathParams: {
      profileId: 123
    }
  },
  response: {
    status: 200
  }
})
successResponseTest() {}
```

## How to run tests

### Configuration

### Test Commands

- Running all tests
- Running individual tests

### Debugging

Debugging flag

## Setting up a provider for testing
