# Spot Workflows [DRAFT]

To make effective use of Spot, we recommend adopting one of two workflows depending on the constraints of your development environment.

[**Vulcan Workflow**](#vulcan-workflow) - strict logic and reason

[**Terran Workflow**](#terran-workflow) - a human element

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
  1. Implement feature using Spot Mock Server to test during development
  1. Install PRODUCTION consumer SDK when ready
  1. Complete and merge feature into `master` branch
  1. Release

## Terran Workflow

### Key advantages

- All the benefits of short-lived feature branches

### Key disadvantages

- Requires consumer team to be diligent in placing features behind build and/or feature flags
- Requires consumer team to co-ordinate with the provider team to enable features

[[/images/spot_workflow_terran.svg|Spot Terran Workflow]]

- **Consumer & Provider Teams**

  1. Checkout new `feature` branch in contract repository
  1. Collaborate new contract updates
  1. Continually run contract tests against latest released version of provider service
  1. Merge feature into `master` branch when tests pass
  1. Generate consumer SDK

- **Provider Team**

  1. Checkout new `feature` branch in provider repository
  1. Implement mock responses
  1. Run contract tests against branched contract
  1. Complete and merge feature into `master` branch
  1. Release
  1. Checkout new `feature` branch
  1. Replace mock responses with real implementation
  1. Merge feature into `master` branch
  1. Release

- **Consumer Team**

  1. Checkout new `feature` branch in consumer repository
  1. Install consumer SDK
  1. Implement feature using Spot Mock Server to test during development
  1. Ensure feature is disabled via a build/feature flag
  1. Complete and merge feature into `master` branch
  1. Release
  1. Co-ordinate with provider team to enable feature

### Provider Mocking

In order to encourage contract tests to be written alongside the contract itself, the Provider service can quickly mock out any responses. This allows the contract updates to be swiftly merged in a passing state. The Provider team can then proceed to replace to mock with the real implementation - with tests already running!

To facilitate mocking, the Spot test runner can be configured to indiscriminately pass a test if the Provider service returns a response including the header `X-Spot-Test-Mock=true`:

```bash
yarn spot test api.ts -u http://mybaseurl --allow-test-mocks
```

### Consumer Release

As Provider implementations against the `master` branch of the contract are not necessarily truly compatible (possibly mocked), the Consumer team must build features using new endpoints behind build/feature flags and co-ordinate with the Provider team before enabling the features.
