# Domain Rules

## RULE-001: Attribute type validation

When creating or saving an attribute, `attrType` must be one of the following values:

- `0`: sale attribute
- `1`: base/spec attribute

Any other value must be rejected.

Expected error code:

- `INVALID_ATTR_TYPE`

Expected behavior:

- The save operation must fail.
- The invalid attribute must not be persisted.
- The returned error must identify invalid attribute type.

---

## RULE-002: Base attribute must bind attribute group

When `attrType=1`, the attribute is a base/spec attribute.

A base/spec attribute must provide a valid `attrGroupId`.

Expected error code:

- `ATTR_GROUP_REQUIRED`

Expected behavior:

- If `attrGroupId` is missing or null, the save operation must fail.
- The base/spec attribute must not be persisted without an attribute group.

---

## RULE-003: Sale attribute must not bind attribute group

When `attrType=0`, the attribute is a sale attribute.

A sale attribute must not bind `attrGroupId`.

Expected error code:

- `SALE_ATTR_GROUP_NOT_ALLOWED`

Expected behavior:

- If `attrType=0` and `attrGroupId` is provided, the save operation must fail.
- Sale attributes must not create attribute-group relation records.

---

## RULE-004: Category relation must be consistent

When an attribute is associated with a category, `catelogId` must exist.

If the attribute is bound to an attribute group, the attribute group must belong to the same category.

Expected error code:

- `CATEGORY_RELATION_INVALID`

Expected behavior:

- Invalid category relation must be rejected.
- Attribute-group relation must not be persisted when category relation is invalid.
