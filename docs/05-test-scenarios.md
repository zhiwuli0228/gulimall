# Test Scenarios

| ID | Scenario | Input | Expected |
|---|---|---|---|
| `TC-001` | Save base attribute with valid `attrGroupId` | `attrType=1`, valid `attrGroupId` | success |
| `TC-002` | Save base attribute without `attrGroupId` | `attrType=1`, `attrGroupId=null` | `ATTR_GROUP_REQUIRED` |
| `TC-003` | Save sale attribute with `attrGroupId` | `attrType=0`, non-null `attrGroupId` | `SALE_ATTR_GROUP_NOT_ALLOWED` |
| `TC-004` | Save attribute with invalid `attrType` | `attrType=9` | `INVALID_ATTR_TYPE` |
| `TC-005` | Save attribute with invalid category relation | mismatched `catelogId` / `attrGroupId` | `CATEGORY_RELATION_INVALID` |

## Test Coverage Expectation

The implementation should contain tests or verification evidence for all scenarios listed above.

If direct Spring context testing is blocked by external dependencies, LoopForge must record the limitation and either:

- generate focused unit tests around service-level validation; or
- generate a degraded verification report explaining why full test execution was not possible.
