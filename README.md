# Cloud Security Labs

## Azure RBAC · Read-only access at resource group scope

Use a lab subscription, a dedicated empty resource group, and a test identity with no inherited roles that grant access to the group. An administrator assigns the built-in **Reader** role to the test identity at the lab resource group scope.

| As the test identity | Expected result |
| --- | --- |
| Open the lab resource group and view its properties | Allowed |
| Try to add a tag to the lab resource group | Denied |
| Open another resource group with no applicable role assignment | Denied |

Sign in separately as the test identity to verify each result. If permissions were just assigned, allow time for propagation and sign in again. Record actual results locally and omit subscription IDs and account details from public notes. When finished, remove the lab role assignment and delete the empty lab resource group.

This is a lab walkthrough. The table lists expected results for the person running it.

## Record your results

| Check | Expected | Observed |
| --- | --- | --- |
| View properties of the lab resource group | Allowed | Pending |
| Add a tag to the lab resource group | Denied | Pending |
| Open a second resource group without a role assignment | Denied | Pending |

Record the test date, assigned role and scope, and the observed result for each check. If a write succeeds unexpectedly, review the test identity’s inherited role assignments and group memberships before repeating the test. Use disposable resources for this exercise.
