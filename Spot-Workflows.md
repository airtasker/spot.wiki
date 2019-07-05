# Spot Workflows

To make effective use of Spot, we recommend adopting one of two workflows depending on the constraints of your development environment.

[**Vulcan Workflow**](#vulcan-workflow)

[**Terran Workflow**](#terran-workflow) - when long lived feature branches are not an option

## Vulcan Workflow

### Key advantages

- Deployed versions of consumers and providers are always compatible with each other
- Allows consumer and provider teams to develop and release completely independently with confidence

### Key disadvantages

- Potentially requires long-lived feature branches

[[/images/spot_workflow_vulcan.svg|Spot Vulcan Workflow]]

- **Consumer & Provider Teams**

  1. Checkout new `feature` branch in contract repository
  1. Collaborate on new contract updates
  1. Generate BETA consumer SDK
  1. Continually run contract tests against latest released version of provider service
  1. Merge feature into `master` branch when tests pass
  1. Generate PRODUCTION consumer SDK

- **Provider Team**

  1. Checkout new `feature` branch in provider repository
  1. Implement feature
  1. Run contract tests against branched contract
  1. Complete and merge feature into `master` branch
  1. Release

- **Consumer Team**

  1. Checkout new `feature` branch in consumer repository
  1. Install BETA consumer SDK
  1. Implement feature using [Spot Mock Server](#mock-server) to test during development
  1. Install PRODUCTION consumer SDK when ready
  1. Complete and merge feature into `master` branch
  1. Release

## Terran Workflow

### Key advantages

- All the benefits of short-lived feature branches

### Key disadvantages

- Requires consumer team to be diligent in placing features behind build and/or feature flags
- Requires consumer team to co-ordinate with the provider team to enable features

[[/images/spot_workflow_draft.svg|Spot Terran Workflow]]

### @draft decorator

The `@draft` decorator when applied to an `@endpoint` will indicate that an endpoint may not be implemented yet, is still subject to change and should not be used in a production environment.

```ts
import { draft, endpoint } from "@airtasker/spot";

@draft
@endpoint({
  method: "POST",
  path: "/users"
})
class CreateUser { ... }
```

Contract verification tests for a `@draft` endpoint should be excluded until the `@draft` decorator is removed in a subsequent contract update.

The Spot test runner is configurable to run `@draft` contract tests on demand for development purposes:

```sh
$ yarn spot test api.ts --includeDraft ...
```

- **Consumer & Provider Teams**

  1. Checkout new `feature` branch in contract repository
  1. Collaborate on new contract updates marking new endpoint as `@draft`
  1. Run contract tests against latest released version of provider service
  1. Merge feature into `master` branch when tests pass
  1. Generate consumer SDK (including endpoint with draft)
  1. Wait for provider team to implement `@draft` endpoint
  1. Remove `@draft` from implemented endpoints
  1. Merge updated contract when tests pass
  1. Generate consumer SDK (including production ready endpoint)

- **Provider Team**

  1. Checkout new `feature` branch in provider repository
  1. Implement new endpoint
  1. Manually run relevant tests using the Spot Test Runner's `--includeDraft` flag
  1. Merge feature into `master` branch when tests pass
  1. Release

- **Consumer Team**

  1. Checkout new `feature` branch in consumer repository
  1. Install consumer SDK (including endpoint with draft)
  1. Implement feature using [Spot Mock Server](#mock-server) to test during development
  1. Complete feature
  1. Optional steps (if provider implementation not ready):
     1. Ensure feature is disabled via a build/feature flag
     1. Merge feature into `master` branch
     1. Release
     1. Checkout new `feature` branch
  1. Install consumer SDK (including production ready endpoint)
  1. Merge feature into `master` branch
  1. Release
  1. Co-ordinate with provider team to enable feature (if feature flagged)

### Consumer Release

As Provider implementations against the `master` branch of the contract do not test against `@draft` endpoints they are not 100% compatible with the entire contract. Consumer team must be careful when using SDKs features based on these endpoints. They should build features using `@draft` endpoints behind build/feature flags and ensure SDKs are updated when endpoints become production ready and co-ordinate with the Provider team before enabling the features.

## Mock Server

[[/images/spot_mock_server.svg|Spot Mock Server]]

Clients will require mocked responses during development which the provider will not be able to immediately provide. Instead, SDK libraries should be configured to route `@draft` endpoints using a base path prepended with `/_draft/`.

Developers can use then use Spot Mock Service as a proxy to provide mocked responses for `@draft` endpoints during development.

**TODO: spot command to start this up**
