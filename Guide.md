# Spot Guide

1. [New Spot project](#1-new-spot-project)
1. [Meta Information](#2-meta-information)
1. [Endpoints](#3-endpoints)
   - [Requests](#endpoint-request)
   - [Responses](#endpoint-response)
   - [Default Response](#default-response)
1. [Types](#4-types)
1. [Contract File Structure](#5-contract-file-structure)
1. [Testing](#6-testing)

## 1. New Spot project

`npx @airtasker/spot init` will generate a new project with the latest version of Spot, `tsconfig.json` and a small sample contract to get started with.

## 2. Meta Information

Some meta information is required for a Spot contract to assist with code generation and testing frameworks. This information is defined on the `@api` class decorator:

```ts
@api({ name: "Company API" })
class Api {}
```

Meta information must be defined only once and in the root contract file (see [Contract File Structure](#5-contract-file-structure)).

For details and available configuration see [@api](Spot-available-methods#api).

## 3. Endpoints

API operations are defined by the class decorator `@endpoint`:

```ts
@endpoint({
  method: "GET",
  path: "/companies/:id"
})
class GetCompany {
  //...
}
```

For details and available configuration see [@endpoint](Spot-available-methods#endpoint).

### Endpoint Request

HTTP request properties are defined on a method annotated with `@request`. Request headers, path parameters, query parameters and bodies are defined via annotated parameters on the method:

```ts
@endpoint({
  method: "POST",
  path: "/companies"
})
class CreateCompany {
  @request
  request(
    @headers
    headers: {
      "My-Request-Header": String;
    },
    @body body: CompanyBody
  ) {}
  //...
}

@endpoint({
  method: "GET",
  path: "/companies/:id/users"
})
class GetUsers {
  @request
  request(
    @pathParams
    pathParams: {
      id: String;
    },
    @queryParams
    queryParams: {
      role?: String;
    }
  ) {}
  //...
}

interface CompanyBody {
  name: String;
}
```

Only one `@request` can be defined for each endpoint.

For details and available configuration see [@request](Spot-available-methods#request), [@headers](Spot-available-methods#headers), [@pathParams](Spot-available-methods#pathparams), [@body](Spot-available-methods#body).

### Endpoint Response

HTTP response properties are defined on methods annotated with `@response`. Response headers and bodies are defined via annotated parameters on the method:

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

  @response({ status: 400 })
  notFoundResponse(@body body: ErrorBody) {}
}

interface CompanyBody {
  name: String;
}

interface ErrorBody {
  message: String;
}
```

For details and available configuration see [@response](Spot-available-methods#response), [@headers](Spot-available-methods#headers), [@pathParams](Spot-available-methods#pathparams) and [@body](Spot-available-methods#body).

#### Default Response

Endpoint may return errors with multiple different HTTP status codes where many or all of them have the same response structure. A default response can be defined to describe these errors collectively rather than individually defining them. Only one `@defaultResponse` may be defined for an endpoint. It has the same structure as a specific `@response` without a defined status code:

```ts
@endpoint({
  method: "POST",
  path: "/companies/:id/users"
})
class CreateUser {
  @request
  request(
    @pathParams
    pathParams: {
      id: String;
    },
    @body body: CreateUserBody
  ) {}

  @response({ status: 201 })
  successResponse(@body body: UserBody) {}

  @defaultResponse
  default(@body body: GenericErrorBody) {}
}

interface CreateUserBody {
  firstName: String;
  lastName: String;
}

interface UserBody {
  name: String;
}

interface GenericErrorBody {
  message: String;
}
```

For details see [@defaultResponse](Spot-available-methods#defaultResponse), [@headers](Spot-available-methods#headers), [@pathParams](Spot-available-methods#pathparams) and [@body](Spot-available-methods#body).

### Endpoint Tests

What good is a contract if we can't prove the provider is fulfulling it? Test cases provide the necessary information for the Spot test runner to execute tests against the provider. Test properties are defined on `@test` annotated methods:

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

  @response({ status: 404 })
  notFoundResponse(@body body: ErrorBody) {}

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

  @test({
    request: {
      pathParams: {
        id: "twitter"
      }
    },
    response: {
      status: 404
    }
  })
  notFoundResponse() {}
}

interface CompanyBody {
  name: String;
}

interface ErrorBody {
  message: String;
}
```

See [Testing](#6-testing) for testing guidelines.

## 4. Types

### Native Types

| Type       | Description                                                                 | Example               |
| ---------- | --------------------------------------------------------------------------- | --------------------- |
| `null`     | The null value                                                              | `avatar: null`        |
| `String`   | A string value                                                              | `name: String`        |
| `Integer`  | An integer (alias for Int32)                                                | `age: Integer`        |
| `Int32`    | A 32-bit integer                                                            | `age: Int32`          |
| `Int64`    | A 64-bit integer                                                            | `timestamp: Int64`    |
| `Float`    | An floating point number                                                    | `average: Float`      |
| `boolean`  | A boolean value                                                             | `isAdmin: boolean`    |
| `Date`     | A `full-date` as defined by https://tools.ietf.org/html/rfc3339#section-5.6 | `dateOfBirth: Date`   |
| `DateTime` | A `date-time` as defined by https://tools.ietf.org/html/rfc3339#section-5.6 | `createdAt: DateTime` |

### Constants

Exact values can be used as types:

`role: "admin"`

These should be used sparingly.

### Optional Fields

Optional fields can specified by adding a `?` to the end of the field name:

```ts
class GetUsers {
  @request
  request(@queryParams queryParams: { page?: Integer });
}
```

### Objects

This is the most used data structure. Object properties can be of any type:

`{ firstName: String, lastName: String, age: Integer }`

### Arrays

`nicknames: String[]`

### Unions

Unions describe types that may be one of a list of types:

`role: "superuser" | "admin" | "member"`, `param: string | number`

### Custom Object Types

```ts
//...
  notFoundResponse(@body body: ErrorBody) {}
//...

interface ErrorBody {
  message: String;
  code: Integer;
}
```

### Type Alias

Types can be aliased to more easily read and understand a contract:

```ts
@endpoint({
  method: "GET",
  path: "/users/:id"
})
class GetUser {
  @request
  request(
    @pathParams
    pathParams: {
      id: UserIdentifier;
    },
    @headers
    headers: { ... }
  );
  //...
}

type UserIdentifier = String;
```

## 5. Contract File Structure

The contract file can easily become large very quickly even with just a couple of endpoints. This is where splitting up the contract can be useful. Spot contracts can be split using `import` statements:

```ts
// api.ts

import { api } from "@airtasker/spot";

import "./endpoints/createcompany";

@api({ name: "Company API" })
class Api {}
```

```ts
// endpoints/createcompany.ts

import { endpoint } from "@airtasker/spot";

@endpoint({
  method: "POST",
  path: "/companies"
})
class CreateCompany {
  // ...
}
```

And recursively:

```ts
// api.ts

import { api } from "@airtasker/spot";

import "./endpoints/userendpoints/index";

@api({ name: "Company API" })
class Api {}
```

```ts
// endpoints/userendpoints/index.ts

import "./getuser";
import "./createuser";
```

```ts
// endpoints/userendpoints/getuser.ts

import { endpoint } from "@airtasker/spot";

@endpoint({
  method: "GET",
  path: "/companies/:companyId/users/:id"
})
class GetUser {
  // ...
}
```

```ts
// endpoints/userendpoints/createuser.ts

import { endpoint } from "@airtasker/spot";

@endpoint({
  method: "POST",
  path: "/companies/:id/users"
})
class CreateUser {
  // ...
}
```

## 6. Testing

The Spot contract testing strategy is inspired by [Pact Contract Testing](https://docs.pact.io/how_pact_works).

### Test Runner

Given the following contract and test case, the test runner will execute the following steps:

`yarn spot test api.ts -u http://mybaseurl`

- `POST http://mybaseurl/state/initialize`
  - This initial request allows the provider a chance to setup any baseline data required for it to function.
  - It is expected that the provider return a `200` status code response to indicate successful processing.
- `POST http://mybaseurl/state/setup { "name": "a company exists", "params": { "id": "apple" } }`
  - This is dictated by the test case `states` property and may be performed multiple times if more than one state is defined. The states define the state that the provider must be in for the current test case to succeed.
  - It is expected that the provider return a `200` status code response to indicate successful processing.
- `GET http://mybaseurl/companies/apple`
  - This is the request under test.
- The test runner compares the response from the request under test with the expected response shape (including HTTP status, headers and body) and outputs the result.
- `POST http://mybaseurl/state/teardown`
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

#### Configuration

The test runner command requires a base URL to be configured via the `-u` option:

`yarn spot test api.ts -u http://mybaseurl`

The state change routes will default to:

- `{BASE_URL}/state/initialize`
- `{BASE_URL}/state/setup`
- `{BASE_URL}/state/teardown`

The state change routes can be customised via the `-s` option:

`yarn spot test api.ts -u http://mybaseurl -s http://someotherurl/somepath`

This will configure the state change routes to:

- `http://someotherurl/somepath/initialize`
- `http://someotherurl/somepath/setup`
- `http://someotherurl/somepath/teardown`
