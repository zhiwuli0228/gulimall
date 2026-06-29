# Scope

## Purpose

This document defines the scope of the first LoopForge E2E consistency-check fixture for the Gulimall project.

The fixture checks whether the implementation of product attribute and attribute-group rules in `gulimall-product` is consistent with the frozen design documents.

## Included Modules

- `gulimall-product`
- `gulimall-common`

## Included Domain

- Attribute
- Attribute Group
- Category Relation
- Spec Attribute
- Sale Attribute

## Excluded Modules

- `gulimall-order`
- `gulimall-ware`
- `gulimall-coupon`
- `gulimall-member`
- `gulimall-gateway`
- `gulimall-third-party`
- `renren-fast`
- `renren-generator`

## Excluded Flows

- Full SKU publish flow
- Order creation flow
- Inventory lock flow
- Coupon usage flow
- Payment callback flow
- Distributed transaction flow
- Message queue flow
- Gateway routing
- Third-party object storage

## Consistency Check Boundary

The consistency check only validates the rules listed in `02-domain-rules.md`.

The agent must not expand the task to unrelated product, order, ware, member, coupon, gateway, or third-party logic.
