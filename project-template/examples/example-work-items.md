# UC_33 — Manage Countries and Regions — Work Items

**UC Spec:** docs/specs/in-progress/P1_01_UC_33_countries_regions.md
**Pipeline Mode:** pair
**Created:** 2026-04-14

## Assumptions

- Country code is immutable after creation (per AC #4)
- Soft-delete is NOT used for countries/regions (no `IAuditableEntity` in this project yet)
- Region names are unique per country, enforced at DB level with a composite unique index

## Dependency Graph

```
WI-01 (Entities + Migration)
  ├→ WI-02 (DTOs + Validators)
  │    ├→ WI-03 (Create Country) ─┐
  │    └→ WI-06 (Create Region)  ─┤
  ├→ WI-04 (GetById Country)     ─┤ parallel (all depend on WI-01 only)
  ├→ WI-05 (GetAll Countries)    ─┤
  ├→ WI-07 (Delete Country)      ─┤
  └→ WI-08 (Delete Region)       ─┘
                                   → WI-09 (Integration Tests)
```

---

## WI-01: Country + Region Entities and EF Configuration

**Status:** todo
**Depends on:** —

### Required Reads
- `src/Data/AppDbContext.cs` — Add new DbSets
- `src/Features/` — Check existing entity patterns for consistency

### Deliverables
- `src/Features/Countries/Country.cs` — Entity with Id (Guid), Code (string, 2 chars), Name (string, max 100), navigation to Regions
- `src/Features/Countries/Region.cs` — Entity with Id (Guid), Name (string, max 100), CountryId (Guid FK)
- `src/Data/AppDbContext.cs` — Add `DbSet<Country>` and `DbSet<Region>`
- Migration: `dotnet ef migrations add AddCountryAndRegion`

### Error Paths
(none for this work item)

### Tests
- Country_HasCorrectDataAnnotations
- Region_HasCorrectDataAnnotations
- Region_HasForeignKeyToCountry

### Verification
```bash
dotnet build && dotnet ef migrations add AddCountryAndRegion --project src/YourProject --dry-run
```

---

## WI-02: Request/Response DTOs + Validators

**Status:** todo
**Depends on:** WI-01

### Required Reads
- `src/Features/Countries/Country.cs` — Entity properties to map
- `src/Features/Countries/Region.cs` — Entity properties to map

### Deliverables
- `src/Features/Countries/Create/CreateCountryRequest.cs` — `record(string Name, string Code)`
- `src/Features/Countries/Create/CreateCountryResponse.cs` — `record(Guid Id, string Name, string Code)`
- `src/Features/Countries/Create/CreateCountryValidator.cs` — Name required max 100, Code required exactly 2 uppercase
- `src/Features/Countries/Shared/CountryResponse.cs` — `record(Guid Id, string Name, string Code, List<RegionResponse> Regions)`
- `src/Features/Countries/Shared/RegionResponse.cs` — `record(Guid Id, string Name)`
- `src/Features/Regions/Create/CreateRegionRequest.cs` — `record(string Name, Guid CountryId)`
- `src/Features/Regions/Create/CreateRegionResponse.cs` — `record(Guid Id, string Name, Guid CountryId)`
- `src/Features/Regions/Create/CreateRegionValidator.cs` — Name required max 100, CountryId required

### Error Paths
(none — validators don't produce HTTP errors directly)

### Tests
- CreateCountryValidator_ValidRequest_Passes
- CreateCountryValidator_EmptyName_Fails
- CreateCountryValidator_CodeTooLong_Fails
- CreateCountryValidator_CodeLowercase_Fails
- CreateRegionValidator_ValidRequest_Passes
- CreateRegionValidator_EmptyName_Fails

### Verification
```bash
dotnet test --filter "FullyQualifiedName~Validator"
```

---

## WI-03: Create Country Endpoint

**Status:** todo
**Depends on:** WI-01, WI-02

### Required Reads
- `src/Features/Countries/Country.cs` — Entity to create
- `src/Features/Countries/Create/CreateCountryRequest.cs` — Request DTO
- `src/Features/Countries/Create/CreateCountryResponse.cs` — Response DTO
- `src/Data/AppDbContext.cs` — DbContext for persistence

### Deliverables
- `src/Features/Countries/Create/CreateCountryEndpoint.cs` — POST /api/v1/countries → 201 with Location header
- `tests/Features/Countries/Create/CreateCountryEndpointTests.cs`

### Error Paths
| Condition | Error Type | HTTP Status |
|-----------|-----------|-------------|
| Duplicate country code | ConflictError | 409 |

### Tests
- HandleAsync_ValidRequest_ReturnsCreated
- HandleAsync_DuplicateCode_ReturnsConflict

### Verification
```bash
dotnet test --filter "FullyQualifiedName~Countries.Create"
```

---

## WI-04: Get Country By ID Endpoint

**Status:** todo
**Depends on:** WI-01

### Required Reads
- `src/Features/Countries/Country.cs` — Entity with regions navigation
- `src/Features/Countries/Shared/CountryResponse.cs` — Response DTO
- `src/Data/AppDbContext.cs` — DbContext for query

### Deliverables
- `src/Features/Countries/GetById/GetCountryByIdEndpoint.cs` — GET /api/v1/countries/{id} → 200
- `tests/Features/Countries/GetById/GetCountryByIdEndpointTests.cs`

### Error Paths
| Condition | Error Type | HTTP Status |
|-----------|-----------|-------------|
| Country not found | NotFoundError | 404 |

### Tests
- HandleAsync_ExistingCountry_ReturnsOkWithRegions
- HandleAsync_NonExistentId_ReturnsNotFound

### Verification
```bash
dotnet test --filter "FullyQualifiedName~Countries.GetById"
```

---

## WI-05: Get All Countries Endpoint (Paginated)

**Status:** todo
**Depends on:** WI-01

### Required Reads
- `src/Features/Countries/Country.cs` — Entity to query
- `src/Features/Countries/Shared/CountryResponse.cs` — Response DTO
- `src/Data/AppDbContext.cs` — DbContext for query

### Deliverables
- `src/Features/Countries/GetAll/GetAllCountriesEndpoint.cs` — GET /api/v1/countries?offset=0&limit=20 → 200 with X-Total-Count header
- `tests/Features/Countries/GetAll/GetAllCountriesEndpointTests.cs`

### Error Paths
(none — empty list returns 200 with empty array)

### Tests
- HandleAsync_HasCountries_ReturnsPaginatedList
- HandleAsync_NoCountries_ReturnsEmptyList
- HandleAsync_WithOffset_SkipsItems
- HandleAsync_SetsXTotalCountHeader

### Verification
```bash
dotnet test --filter "FullyQualifiedName~Countries.GetAll"
```

---

## WI-06: Create Region Endpoint

**Status:** todo
**Depends on:** WI-01, WI-02

### Required Reads
- `src/Features/Countries/Region.cs` — Entity to create
- `src/Features/Regions/Create/CreateRegionRequest.cs` — Request DTO
- `src/Features/Regions/Create/CreateRegionResponse.cs` — Response DTO
- `src/Data/AppDbContext.cs` — DbContext for persistence

### Deliverables
- `src/Features/Regions/Create/CreateRegionEndpoint.cs` — POST /api/v1/regions → 201
- `tests/Features/Regions/Create/CreateRegionEndpointTests.cs`

### Error Paths
| Condition | Error Type | HTTP Status |
|-----------|-----------|-------------|
| Country not found | NotFoundError | 404 |
| Duplicate region name in country | ConflictError | 409 |

### Tests
- HandleAsync_ValidRequest_ReturnsCreated
- HandleAsync_NonExistentCountry_ReturnsNotFound
- HandleAsync_DuplicateNameInCountry_ReturnsConflict

### Verification
```bash
dotnet test --filter "FullyQualifiedName~Regions.Create"
```

---

## WI-07: Delete Country Endpoint

**Status:** todo
**Depends on:** WI-01

### Required Reads
- `src/Features/Countries/Country.cs` — Entity with regions navigation
- `src/Data/AppDbContext.cs` — DbContext for deletion

### Deliverables
- `src/Features/Countries/Delete/DeleteCountryEndpoint.cs` — DELETE /api/v1/countries/{id} → 204
- `tests/Features/Countries/Delete/DeleteCountryEndpointTests.cs`

### Error Paths
| Condition | Error Type | HTTP Status |
|-----------|-----------|-------------|
| Country not found | NotFoundError | 404 |
| Country has regions | ConflictError | 409 |

### Tests
- HandleAsync_ExistingCountryNoRegions_ReturnsNoContent
- HandleAsync_NonExistentId_ReturnsNotFound
- HandleAsync_CountryWithRegions_ReturnsConflict

### Verification
```bash
dotnet test --filter "FullyQualifiedName~Countries.Delete"
```

---

## WI-08: Delete Region Endpoint

**Status:** todo
**Depends on:** WI-01

### Required Reads
- `src/Features/Countries/Region.cs` — Entity to delete
- `src/Data/AppDbContext.cs` — DbContext for deletion

### Deliverables
- `src/Features/Regions/Delete/DeleteRegionEndpoint.cs` — DELETE /api/v1/regions/{id} → 204
- `tests/Features/Regions/Delete/DeleteRegionEndpointTests.cs`

### Error Paths
| Condition | Error Type | HTTP Status |
|-----------|-----------|-------------|
| Region not found | NotFoundError | 404 |

### Tests
- HandleAsync_ExistingRegion_ReturnsNoContent
- HandleAsync_NonExistentId_ReturnsNotFound

### Verification
```bash
dotnet test --filter "FullyQualifiedName~Regions.Delete"
```

---

## WI-09: Integration Tests

**Status:** todo
**Depends on:** WI-01 through WI-08

### Required Reads
- All endpoint files from WI-03 through WI-08
- Test infrastructure (fixtures, factories)

### Deliverables
- `tests/Integration/Countries/CountriesIntegrationTests.cs` — Full CRUD happy-path E2E
- `tests/Integration/Regions/RegionsIntegrationTests.cs` — Full CRUD happy-path E2E

### Error Paths
(covered by individual work item tests)

### Tests
- CreateCountry_GetById_ReturnsCreatedCountry
- CreateCountry_GetAll_AppearsInList
- CreateCountry_Delete_Succeeds
- CreateRegion_GetCountryById_IncludesRegion
- DeleteRegion_GetCountryById_RegionRemoved

### Verification
```bash
dotnet test --filter "FullyQualifiedName~Integration"
```

---

## Accepted Findings

(populated after review loop — MEDIUM and LOW findings that don't block progress)
