# API Contract

## POST /product/attr/save

### Purpose

Create or save a product attribute.

### Request Fields

| Field | Type | Required | Description |
|---|---|---:|---|
| `attrName` | string | yes | Attribute name |
| `attrType` | integer | yes | `0` sale attribute, `1` base/spec attribute |
| `catelogId` | long | yes | Category ID |
| `attrGroupId` | long | conditional | Required for base/spec attribute, forbidden for sale attribute |

### Business Rules

The endpoint must satisfy:

- `RULE-001`
- `RULE-002`
- `RULE-003`
- `RULE-004`

### Error Codes

| Condition | Error Code |
|---|---|
| `attrType` is not `0` or `1` | `INVALID_ATTR_TYPE` |
| `attrType=1` and `attrGroupId` is missing | `ATTR_GROUP_REQUIRED` |
| `attrType=0` and `attrGroupId` is provided | `SALE_ATTR_GROUP_NOT_ALLOWED` |
| category and attribute-group relation is invalid | `CATEGORY_RELATION_INVALID` |

### Expected Success Behavior

When the request is valid:

- Attribute is persisted.
- Required relation records are persisted.
- Response indicates success.

### Expected Failure Behavior

When the request violates any listed rule:

- Attribute must not be persisted.
- Relation records must not be persisted.
- Response must expose the expected error code.
