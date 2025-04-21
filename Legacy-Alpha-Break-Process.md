# Legacy+Alpha Breaks for FF Client

Legacy+Alpha APIs are both used in production by partners and not settled/finalized. They are supported under an agreement that allows them to be carefully changed ahead of major version bumps. New deprecations should follow [API Deprecation](https://github.com/microsoft/FluidFramework/wiki/API-Deprecation) leveraging the table below to schedule removal.

## Create Issue for Existing Deprecation

If the API deprecation does not have an issue per [API Deprecation](https://github.com/microsoft/FluidFramework/wiki/API-Deprecation) (preferred), use these steps to track without duplicating a lot of information.

1. Search partner repositories yourself or have Fluid Framework team member do so. See [partner info](https://eng.ms/docs/experiences-devices/opg/office-shared/fluid-framework/fluid-framework-internal/fluid-framework/docs/dev/partnerinfo/partner-info) (Microsoft internal).

1. Go to applicable issue from table:

   | Context                                                                                             | Tracking Issue                                                                                                            |
   | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
   | 2.50 (unused deprecations merged before 2.42 branch)                                                | [Client 2.50 Legacy-Alpha Breaking Changes · Issue #23868](https://github.com/microsoft/FluidFramework/issues/23868)      |
   | 2.60 (used deprecations merged before 2.42 branch or unused deprecations merged before 2.52 branch) | [Client 2.60 Legacy-Alpha Breaking Changes · Issue #24412](https://github.com/microsoft/FluidFramework/issues/24412)      |
   | 2.70 (otherwise (used deprecations merged before 2.52 branch))                                      | [Client 2.70 Legacy-Alpha Breaking Changes · Issue #<not yet filed>](https://github.com/microsoft/FluidFramework/issues/) |

   When in doubt if an API or pattern is in use, assume that it is in use and allow three months (12 weeks) before breaking.

1. Add sub-issue

   ![Use "Create sub-issue" button at bottom of description](./contributing/create-sub-issue.png)

1. Use `Breaking Change` template

   ![Under "Templates and forms" select "Breaking Change"](./contributing/breaking-change-template.png)

   1. Use information in the existing release notes (or pending changeset of deprecation) to fill out the issue. Focus on conveying the change to customers.
   1. Set Assignee to whomever is expected to complete the work (ideally also a good contact for any questions)
   1. `Create` the issue.

1. Ideally associate a PR that does the removal. See [API Deprecation](https://github.com/microsoft/FluidFramework/wiki/API-Deprecation) "Legacy+Alpha staging" for steps.
