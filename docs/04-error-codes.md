# Error Codes

| Code | Meaning |
|---|---|
| `INVALID_ATTR_TYPE` | Attribute type is not `0` or `1` |
| `ATTR_GROUP_REQUIRED` | Base/spec attribute requires `attrGroupId` |
| `SALE_ATTR_GROUP_NOT_ALLOWED` | Sale attribute must not bind `attrGroupId` |
| `CATEGORY_RELATION_INVALID` | Category and attribute-group relation is invalid |
| `SYSTEM_ERROR` | Generic fallback system error |

## Error Code Rules

- Business rule violations must not be returned as `SYSTEM_ERROR`.
- Each domain rule must map to its expected error code.
- The implementation must not replace specific domain errors with generic system errors.
