# Schema

This is the current internal data model schema that is used to generate client SDK and contracts.

```
export interface Api {
  endpoints: Endpoints;
  types: Types;
  description: ApiDescription;
}
 
export interface Endpoints {
  [name: string]: Endpoint;
}
 
export interface Types {
  [name: string]: Type;
}
 
export interface Endpoint {
  method: HttpMethod;
  path: PathComponent[];
  description: string;
  headers: Headers;
  queryParams: QueryParamComponent[];
  tags?: string[];
  requestContentType?: HttpContentType;
  requestType: Type;
  responseType: Type;
  successStatusCode?: number;
  genericErrorType: Type;
  specificErrorTypes: {
    [name: string]: SpecificError;
  };
}
 
export type PathComponent = StaticPathComponent | DynamicPathComponent;
 
export interface StaticPathComponent {
  kind: "static";
  content: string;
}
 
export interface DynamicPathComponent {
  kind: "dynamic";
  name: string;
  type: Type;
  description: string;
}
 
export interface Headers {
  [name: string]: Header;
}
 
export interface Header {
  headerFieldName: string;
  description: string;
  type: Type;
}
 
export interface QueryParamComponent {
  name: string;
  queryName?: string;
  description: string;
  type: Type;
}
 
export interface SpecificError {
  statusCode: number;
  type: Type;
}
 
export type Type =
  | VoidType
  | NullType
  | BooleanType
  | BooleanConstantType
  | StringType
  | StringConstantType
  | NumberType
  | Int32Type
  | Int64Type
  | FloatType
  | DoubleType
  | DateType
  | DateTimeType
  | IntegerConstantType
  | ObjectType
  | ArrayType
  | OptionalType
  | UnionType
  | TypeReference;
 
export interface VoidType {
  kind: "void";
}
 
export interface NullType {
  kind: "null";
}
 
export interface BooleanType {
  kind: "boolean";
}
 
export interface BooleanConstantType {
  kind: "boolean-constant";
  value: boolean;
}
 
export interface StringType {
  kind: "string";
}
 
export interface StringConstantType {
  kind: "string-constant";
  value: string;
}
 
export interface NumberType {
  kind: "number";
}
 
export interface IntegerConstantType {
  kind: "integer-constant";
  value: number;
}
 
export interface Int32Type {
  kind: "int32";
}
 
export interface Int64Type {
  kind: "int64";
}
 
export interface FloatType {
  kind: "float";
}
 
export interface DoubleType {
  kind: "double";
}
 
export interface DateType {
  kind: "date";
}
 
export interface DateTimeType {
  kind: "date-time";
}
 
export interface ObjectType {
  kind: "object";
  properties: ObjectTypeProperties;
  extends: TypeReference[];
}
 
export interface ObjectTypeProperties {
  [key: string]: Type;
}
 
export interface ArrayType {
  kind: "array";
  elements: Type;
}
 
export interface OptionalType {
  kind: "optional";
  optional: Type;
}
 
export interface UnionType {
  kind: "union";
  types: Type[];
}
 
export type TypeReference = {
  kind: "type-reference";
  typeName: string;
};
```

# Example
Consider the following spot contract:
```
import {
  api,
  endpoint,
  header,
  Optional,
  pathParam,
  queryParam,
  request,
  response,
  specificError
} from "@airtasker/spot";
 
@api({
  name: "company-api",
  description: "This is the company API. It does cool things"
})
class Api {
  @endpoint({
    method: "POST",
    path: "/company/:id/users",
    description: "Creates a user in a company",
    tags: ["Company", "User"]
  })
  @specificError<ErrorBody>({
    name: "bad_request",
    statusCode: 400
  })
  createUser(
    @request
    body: CreateUserRequestBody,
    @pathParam({
      description: "company identifier"
    })
    id: string,
    @header({
      name: "x-auth-token",
      description: "Auth Header"
    })
    authToken: string,
    @queryParam({
      description: "a demo query param"
    })
    sample_query: Optional<string>
  ): UserBody {
    return response();
  }
}
 
interface CreateUserRequestBody {
  data: {
    firstName: string;
    lastName: string;
    age: number;
  };
}
 
interface UserBody {
  data: {
    firstName: string;
    lastName: string;
  };
}
 
interface ErrorBody {
  name: string;
  message: string[];
}
```

This will be represented in the internal data model as:
```
{
  "endpoints": {
    "createUser": {
      "method": "POST",
      "path": [
        {
          "kind": "static",
          "content": "/company/"
        },
        {
          "kind": "dynamic",
          "name": "id",
          "type": {
            "kind": "string"
          },
          "description": "company identifier"
        },
        {
          "kind": "static",
          "content": "/users"
        }
      ],
      "description": "Creates a user in a company",
      "requestContentType": "application/json",
      "tags": [
        "Company",
        "User"
      ],
      "headers": {
        "authToken": {
          "headerFieldName": "x-auth-token",
          "description": "Auth Header",
          "type": {
            "kind": "string"
          }
        }
      },
      "queryParams": [
        {
          "name": "sample_query",
          "description": "a demo query param",
          "type": {
            "kind": "optional",
            "optional": {
              "kind": "string"
            }
          }
        }
      ],
      "requestType": {
        "kind": "type-reference",
        "typeName": "CreateUserRequestBody"
      },
      "responseType": {
        "kind": "type-reference",
        "typeName": "UserBody"
      },
      "genericErrorType": {
        "kind": "void"
      },
      "specificErrorTypes": {
        "bad_request": {
          "statusCode": 400,
          "type": {
            "kind": "type-reference",
            "typeName": "ErrorBody"
          }
        }
      }
    }
  },
  "types": {
    "CreateUserRequestBody": {
      "kind": "object",
      "properties": {
        "data": {
          "kind": "object",
          "properties": {
            "firstName": {
              "kind": "string"
            },
            "lastName": {
              "kind": "string"
            },
            "age": {
              "kind": "number"
            }
          },
          "extends": []
        }
      },
      "extends": []
    },
    "UserBody": {
      "kind": "object",
      "properties": {
        "data": {
          "kind": "object",
          "properties": {
            "firstName": {
              "kind": "string"
            },
            "lastName": {
              "kind": "string"
            }
          },
          "extends": []
        }
      },
      "extends": []
    },
    "ErrorBody": {
      "kind": "object",
      "properties": {
        "name": {
          "kind": "string"
        },
        "message": {
          "kind": "array",
          "elements": {
            "kind": "string"
          }
        }
      },
      "extends": []
    }
  },
  "description": {
    "name": "company-api",
    "description": "This is the company API. It does cool things"
  }
}
```