# Contract Testing [DRAFT]

What good is a contract if we can't prove the provider is fulfulling it?

Why test? mention something about backwards compatibility -> link to empty doc (TODO)

## What to test / What not to test

Functional vs non-functional testing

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

Test cases provide the necessary information for the Spot test runner to execute tests against the provider. Test properties are defined on `@test` annotated methods:

### Response

Name your test

### Request

#### Sending a contractually invalid request

when trying to trigger "error" responses, you may need to send an invalid request. To do this use the option `allowInvalidRequest: true` in the `@test` annotation. Be careful to choose request attributes that are extremely likely to remain invalid in the future. For example:

Example

#### Sending a contractually valid request

Avoid this approach unless the first approach is not possible to trigger the desired error, you will need to send a valid request. In this case, try to choose values which are likely to remain invalid into the future.

Example

### States

params - this is where the provider team can help you out in

## How to run tests

### Configuration

### Test Commands

- Running all tests
- Running individual tests

### Debugging

Debugging flag

## Setting up a provider for testing
