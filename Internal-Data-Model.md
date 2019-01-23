# Schema

This is the current internal data model schema that is used to generate contracts.

```TypeScript
export interface ContractDefinition {
  api: ApiDefinition;
  endpoints: EndpointDefinition[];
  types: TypeDefinition[];
}

export interface TypeDefinition {
  name: string;
  description?: string;
  type: DataType;
}

export interface ApiDefinition {
  name: string;
  description?: string;
}

export interface EndpointDefinition {
  name: string;
  description?: string;
  tags: string[];
  method: HttpMethod;
  path: string;
  request: RequestDefinition;
  responses: ResponseDefinition[];
  defaultResponse?: DefaultResponseDefinition;
}

export interface RequestDefinition {
  headers: HeaderDefinition[];
  pathParams: PathParamDefinition[];
  queryParams: QueryParamDefinition[];
  body?: BodyDefinition;
}

/** A response inherits all the properties of default response, as well as specifying a specific status code. */
export interface ResponseDefinition extends DefaultResponseDefinition {
  status: number;
}

/** The default response, is the assumed response when no status code is specified. */
export interface DefaultResponseDefinition {
  description?: string;
  headers: HeaderDefinition[];
  body?: BodyDefinition;
}

export interface HeaderDefinition {
  name: string;
  description?: string;
  type: DataType;
  optional: boolean;
}

export interface PathParamDefinition {
  name: string;
  description?: string;
  type: DataType;
}

export interface QueryParamDefinition {
  name: string;
  description?: string;
  type: DataType;
  optional: boolean;
}

export interface BodyDefinition {
  description?: string;
  type: DataType;
}
```

# Example

Consider the following spot contract:

```TypeScript
import {
  api,
  body,
  defaultResponse,
  endpoint,
  headers,
  pathParams,
  queryParams,
  request,
  response
} from "@airtasker/spot";

/** This is the company API. It does cool things */
@api({ name: "company-api" })
class Api {}

/** Creates a user in a company */
@endpoint({
  method: "POST",
  path: "/company/:id/users",
  tags: ["Company", "User"]
})
class CreateUser {
  @request
  request(
    @headers
    headers: {
      /** Auth header */
      "x-auth-token": string;
    },
    @pathParams
    pathParams: {
      /** company identifier */
      id: string;
    },
    @body body: CreateUserRequestBody
  ) {}

  @response({ status: 201 })
  successfulResponse(
    @headers
    headers: {
      Location: string;
    },
    @body body: UserBodyResponse
  ) {}

  @response({ status: 400 })
  badRequestResponse(@body body: ErrorBody) {}
}

/** Retrieve users */
@endpoint({
  method: "GET",
  path: "/users",
  tags: ["User"]
})
class GetUsers {
  @request
  request(
    @headers
    headers: {
      /** Auth header */
      "x-auth-token": string;
    },
    @queryParams
    queryParams: {
      /** Search term */
      search?: string;
    }
  ) {}

  @response({ status: 200 })
  successfulResponse(@body body: UserListBodyResponse) {}

  @defaultResponse
  defaultResponse(@body body: ErrorBody) {}
}

interface CreateUserRequestBody {
  data: {
    firstName: string;
    lastName: string;
    age: number;
  };
}

interface UserBody {
  firstName: string;
  lastName: string;
}

interface UserBodyResponse {
  data: UserBody;
}

interface UserListBodyResponse {
  data: UserBody[];
}

interface ErrorBody {
  name: string;
  message: string[];
}
```

This will be represented in the internal data model as:

```json
{
  "api": {
    "name": "company-api",
    "description": "This is the company API. It does cool things"
  },
  "endpoints": [
    {
      "name": "CreateUser",
      "description": "Creates a user in a company",
      "tags": ["Company", "User"],
      "method": "POST",
      "path": "/company/:id/users",
      "request": {
        "headers": [
          {
            "name": "x-auth-token",
            "description": "Auth header",
            "type": { "kind": "string" },
            "optional": false
          }
        ],
        "pathParams": [
          {
            "name": "id",
            "description": "company identifier",
            "type": { "kind": "string" }
          }
        ],
        "queryParams": [],
        "body": {
          "type": {
            "kind": "type-reference",
            "referenceKind": "object",
            "name": "CreateUserRequestBody",
            "location": "/Users/leslie/Airtasker/Code/spot_test/api.ts"
          }
        }
      },
      "responses": [
        {
          "headers": [
            {
              "name": "Location",
              "type": { "kind": "string" },
              "optional": false
            }
          ],
          "body": {
            "type": {
              "kind": "type-reference",
              "referenceKind": "object",
              "name": "UserBodyResponse",
              "location": "/Users/leslie/Airtasker/Code/spot_test/api.ts"
            }
          },
          "status": 201
        },
        {
          "headers": [],
          "body": {
            "type": {
              "kind": "type-reference",
              "referenceKind": "object",
              "name": "ErrorBody",
              "location": "/Users/leslie/Airtasker/Code/spot_test/api.ts"
            }
          },
          "status": 400
        }
      ]
    },
    {
      "name": "GetUsers",
      "description": "Retrieve users",
      "tags": ["User"],
      "method": "GET",
      "path": "/users",
      "request": {
        "headers": [
          {
            "name": "x-auth-token",
            "description": "Auth header",
            "type": { "kind": "string" },
            "optional": false
          }
        ],
        "pathParams": [],
        "queryParams": [
          {
            "name": "search",
            "description": "Search term",
            "type": { "kind": "string" },
            "optional": true
          }
        ]
      },
      "responses": [
        {
          "headers": [],
          "body": {
            "type": {
              "kind": "type-reference",
              "referenceKind": "object",
              "name": "UserListBodyResponse",
              "location": "api.ts"
            }
          },
          "status": 200
        }
      ],
      "defaultResponse": {
        "headers": [],
        "body": {
          "type": {
            "kind": "type-reference",
            "referenceKind": "object",
            "name": "ErrorBody",
            "location": "api.ts"
          }
        }
      }
    }
  ],
  "types": [
    {
      "name": "UserBodyResponse",
      "type": {
        "kind": "object",
        "properties": [
          {
            "name": "data",
            "type": {
              "kind": "type-reference",
              "referenceKind": "object",
              "name": "UserBody",
              "location": "api.ts"
            },
            "optional": false
          }
        ]
      }
    },
    {
      "name": "ErrorBody",
      "type": {
        "kind": "object",
        "properties": [
          { "name": "name", "type": { "kind": "string" }, "optional": false },
          {
            "name": "message",
            "type": { "kind": "array", "elements": { "kind": "string" } },
            "optional": false
          }
        ]
      }
    },
    {
      "name": "CreateUserRequestBody",
      "type": {
        "kind": "object",
        "properties": [
          {
            "name": "data",
            "type": {
              "kind": "object",
              "properties": [
                {
                  "name": "firstName",
                  "type": { "kind": "string" },
                  "optional": false
                },
                {
                  "name": "lastName",
                  "type": { "kind": "string" },
                  "optional": false
                },
                {
                  "name": "age",
                  "type": { "kind": "number" },
                  "optional": false
                }
              ]
            },
            "optional": false
          }
        ]
      }
    },
    {
      "name": "UserListBodyResponse",
      "type": {
        "kind": "object",
        "properties": [
          {
            "name": "data",
            "type": {
              "kind": "array",
              "elements": {
                "kind": "type-reference",
                "referenceKind": "object",
                "name": "UserBody",
                "location": "api.ts"
              }
            },
            "optional": false
          }
        ]
      }
    },
    {
      "name": "UserBody",
      "type": {
        "kind": "object",
        "properties": [
          {
            "name": "firstName",
            "type": { "kind": "string" },
            "optional": false
          },
          {
            "name": "lastName",
            "type": { "kind": "string" },
            "optional": false
          }
        ]
      }
    }
  ]
}
```
