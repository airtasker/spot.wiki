## `@api`

Define an API. This is required and must only be defined once:

```TypeScript
import { api } from "@airtasker/spot";

@api({
  name: "My API",
  description: "My really cool API"
})
class MyAPI {}
```

| Field         | Description                           |
| ------------- | ------------------------------------- |
| `name`        | (**required**) Name of the API        |
| `description` | (**required**) Description of the API |

## `@endpoint`

Define a HTTP endpoint for the API. An endpoint describes a particular HTTP action on a URL path:

```TypeScript
import { endpoint, header, pathParam, queryParam, request, response, specificError } from "@airtasker/spot";

class MyUserEndpoints {
  // GET /users expects a mandatory `search_term` query parameter and returns a list of users.
  @endpoint({
    method: "GET",
    path: "/users",
    description: "Retrieve all users",
    tags: ["Users"]
  })
  getUsers(@queryParam({ description: "Search term" }) search_term: Optional<string>): UserResponse[] {
    return response();
  }

  // GET /users/:id returns a user by their unique identifier.
  @endpoint({
    method: "GET",
    path: "/users/:id",
    description: "Get user by id",
    tags: ["Users"]
  })
  getUser(@pathParam({ description: "Unique user identifier" }) id: string): UserResponse {
    return response();
  }

  // POST /users creates a user, expecting an authorization token to be present.
  @endpoint({
    method: "POST",
    path: "/users",
    description: "Create a user",
    tags: ["Users"]
  })
  @specificError<ApiErrorResponse>({
    name: "unauthorized",
    statusCode: 401
  })
  createUser(
    @request req: CreateUserRequest,
    @header({
      name: "Authorization",
      description: "This is the authorization token"
    })
    authToken: Optional<string>
  ): CreateUserResponse {
    return response();
  }
}

interface User {
  firstName: string;
  lastName: string;
}

type UserResponse = User;
type UserListResponse = User[];

interface CreateUserRequest {
  firstName: string;
  lastName: string;
}

interface CreateUserResponse {
  success: boolean;
}

interface ApiErrorResponse {
  message: string;
}
```

| Field                | Default            | Description                                              |
| -------------------- | ------------------ | -------------------------------------------------------- |
| `method`             |                    | (**required**) [HTTP method](#suppported-http-methods)   |
| `path`               |                    | (**required**) URL path                                  |
| `description`        | `""`               | Description of the endpoint                              |
| `requestContentType` | `application/json` | Content type of the request body                         |
| `successStatusCode`  | `200`              | HTTP status code for a successful response               |
| `tags`               |                    | List of tags used for endpoint grouping in documentation |

### `@request`

Define a request body for requests that require one. This is commonly used for `POST` and `PUT` requests and is not allowed for `GET` requests:

```TypeScript
class MyUserEndpoints {
  //...
  @endpoint({
    method: "POST",
    path: "/users"
  })
  createUser(
    @request req: CreateUserRequest
  ): UserResponse {
    return response();
  }

  @endpoint({
    method: "PUT",
    path: "/users/:id"
  })
  updateUser(
    @pathParam({ description: "User unique identifier" }) id: string,
    @request req: UpdateUserRequest
  ): UserResponse {
    return response();
  }
  //...
}

interface CreateUserRequest {
  firstName: string;
  lastName: string;
}

interface UpdateUserRequest {
  lastName: string;
}
```

### `@header`

Define a request header. `@header` can be used multiple times to define multiple headers:

```TypeScript
  //...
  @endpoint({
    method: "POST",
    path: "/users",
    description: "Create a user"
  })
  createUser(
    @request req: CreateUserRequest,
    @header({
      name: "Authorization",
      description: "This is the authorization token"
    })
    authToken: Optional<string>
  ): CreateUserResponse {
    return response();
  }
  //...
```

| Field         | Description                       |
| ------------- | --------------------------------- |
| `name`        | (**required**) Name of the header |
| `description` | Description of the header         |

### `@pathParam`

Define path parameters that appear in the `path` provided in `@endpoint()`. For example if the path is `/users/:id`, the endpoint method must define a matching argument with `@pathParam() id: string`::

```TypeScript
  //...
  @endpoint({
    method: "GET",
    path: "/users/:id",
    description: "Get user by id"
  })
  getUser(@pathParam({ description: "Unique user identifier" }) id: string): UserResponse {
    return response();
  }
  //...
```

**Note**: the name of the argument must match the name of the path parameter.

| Field         | Description                       |
| ------------- | --------------------------------- |
| `description` | Description of the path parameter |

### `@queryParam`

Define query parameters. `@queryParam` can be used multiple times to define multiple query parameters:

```TypeScript
  //...
  @endpoint({
    method: "GET",
    path: "/users",
    description: "Retrieve all users"
  })
  getUsers(@queryParam({ name: "search-term", description: "Search term" }) search_term: Optional<string>): UserResponse[] {
    return response();
  }
  //...
```

**Note**: the name of the argument must match the name of the query parameter.

| Field         | Description                        |
| ------------- | ---------------------------------- |
| `name`        | Name of the query parameter        |
| `description` | Description of the query parameter |

### `@specificError<T>`

Define a known error for the endpoint. `@specificError` can be used multiple times to define multiple errors. `T` must be replaced with the response type when the error occurs, for example `@specificError<UnauthorizedErrorResponse>`:

```TypeScript
  //...
  @endpoint({
    method: "POST",
    path: "/users",
    description: "Create a user"
  })
  @specificError<UnauthorizedErrorResponse>({
    name: "unauthorized",
    statusCode: 401
  })
  createUser(
    //...
  ): CreateUserResponse {
    return response();
  }
  //...
```

| Field        | Description                                   |
| ------------ | --------------------------------------------- |
| `name`       | (**required**) Name of the error              |
| `statusCode` | (**required**) HTTP status code for the error |

### `@genericError<T>`

Define a default error for the endpoint. This can only be used once for an `@endpoint`. `T` must be replaced with the response type when the error occurs, for example `@genericError<ApiErrorResponse>`:

```TypeScript
  //...
  @endpoint({
    method: "POST",
    path: "/users",
    description: "Create a user"
  })
  @genericError<ApiErrorResponse>()
  createUser(
    //...
  ): CreateUserResponse {
    return response();
  }
  //...
```

## Matcher Types

| Type          | Description                                                                                             | Example                                                |
| ------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `string`      | A string value                                                                                          | `name: string`                                         |
| `number`      | A number value                                                                                          | `numPencils: number`                                   |
| `Int32`       | A 32-bit integer                                                                                        | `age: Int32`                                           |
| `Int64`       | A 64-bit integer                                                                                        | `numAtoms: Int64`                                      |
| `Float`       | A 32-bit floating point number                                                                          | `weight: Float`                                        |
| `Double`      | A 64-bit floating point number                                                                          | `price: Double`                                        |
| `boolean`     | A boolean value                                                                                         | `isAdmin: boolean`                                     |
| `Date`        | [ISO-8601](https://www.iso.org/iso-8601-date-and-time-format.html) string representation of a date      | `dateOfBirth: Date`                                    |
| `DateTime`    | [ISO-8601](https://www.iso.org/iso-8601-date-and-time-format.html) string representation of a date-time | `createdAt: DateTime`                                  |
| Constant      | An exact value                                                                                          | `role: "admin"`                                        |
| `Optional<T>` | An optional value                                                                                       | `role: Optional<string>`                               |
| Union         | One-of                                                                                                  | `role: "admin" \| "member"`, `param: string \| number` |
| Array         | Collection                                                                                              | `nicknames: string[]`                                  |
| Object        | An object matcher                                                                                       | `person: { firstName: string, lastName: string }`      |

## Suppported HTTP Methods

`GET, HEAD, POST, PUT, DELETE, CONNECT, OPTIONS, TRACE, PATCH`
