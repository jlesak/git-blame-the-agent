# UC_33 — Manage Countries and Regions

**Phase:** 1 — Master Data
**Priority:** 1
**Status:** todo
**Pipeline Mode:** pair

## Description

As a system administrator, I need to manage countries and regions so that the sales planning process can reference standardized geographic data.

## Acceptance Criteria

1. Admin can create a new country with a unique 2-letter ISO code and display name
2. Admin can list all countries with pagination (offset/limit)
3. Admin can get a single country by ID, including its regions
4. Admin can update a country's display name (code is immutable after creation)
5. Admin can delete a country only if it has no associated regions
6. Admin can create a region linked to an existing country
7. Admin can delete a region
8. Duplicate country codes return 409 Conflict
9. Deleting a country with regions returns 409 Conflict with a descriptive message
10. All endpoints require authentication

## Notes

- Country code must be uppercase, exactly 2 characters (ISO 3166-1 alpha-2)
- Region names must be unique within a country but can repeat across countries
- This UC has no dependencies — it can be implemented first
- Consider soft-delete if the project uses `IAuditableEntity` pattern
