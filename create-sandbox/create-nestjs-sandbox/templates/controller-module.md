<controller_module_template>
For each identified controller, generate these files following this pattern.

Replace `{{Controller}}` with PascalCase controller name (e.g., `Cards`), `{{controller}}` with kebab-case (e.g., `cards`), and `{{controllerPath}}` with the URL path segments from the original API.

```typescript
// src/controllers/{{controller}}/{{controller}}.module.ts
import { Module } from '@nestjs/common';
import { {{Controller}}Controller } from './{{controller}}.controller';
import { {{Controller}}Service } from './{{controller}}.service';

@Module({
  controllers: [{{Controller}}Controller],
  providers: [{{Controller}}Service],
})
export class {{Controller}}Module {}
```
</controller_module_template>

<controller_endpoint_template>
```typescript
// src/controllers/{{controller}}/{{controller}}.controller.ts
import { Controller, Post, Param, Body } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiParam, ApiBody, ApiResponse } from '@nestjs/swagger';
import { {{Controller}}Service } from './{{controller}}.service';
// Import DTOs for each endpoint action:
// import { {{Action}}RequestDto } from './dto/{{action}}-request.dto';

@ApiTags('{{controller}}')
@Controller('sandbox/:sandboxId/{{controllerPath}}')
export class {{Controller}}Controller {
  constructor(private readonly {{controller}}Service: {{Controller}}Service) {}

  // Generate one endpoint per action identified in the parsed data:
  //
  // @Post('{{actionPath}}')
  // @ApiOperation({ summary: '{{Action description from original URL}}' })
  // @ApiParam({ name: 'sandboxId', description: 'Sandbox identifier' })
  // @ApiBody({ type: {{Action}}RequestDto })
  // @ApiResponse({ status: 200, description: '{{Action}} response', type: {{Action}}ResponseDto })
  // async {{actionName}}(
  //   @Param('sandboxId') sandboxId: string,
  //   @Body() requestDto: {{Action}}RequestDto,
  // ): Promise<{{Action}}ResponseDto> {
  //   return this.{{controller}}Service.{{actionName}}(sandboxId, requestDto);
  // }
}
```

**Notes:**
- Use `@Post()` for endpoints that match POST requests in the original API
- The `{{controllerPath}}` comes from the URL path segments (the controller segment from the `{api}/{controller}/{action}` pattern)
- Each action method delegates to the service
</controller_endpoint_template>

<controller_service_template>
Controller services query the entity store and build API responses dynamically.
Entity type names used in queries match whatever was discovered from the API data.

```typescript
// src/controllers/{{controller}}/{{controller}}.service.ts
import { Injectable } from '@nestjs/common';
import { SandboxService } from '../../sandbox/sandbox.service';

@Injectable()
export class {{Controller}}Service {
  constructor(private readonly sandboxService: SandboxService) {}

  // Generate one method per action. Each method:
  // 1. Extracts lookup/filter parameters from the request DTO
  // 2. Queries the entity store using SandboxService methods
  // 3. Filters/transforms entities based on request parameters
  // 4. Constructs the API response in the exact format of the original sample response
  //
  // --- SEARCH ENDPOINT PATTERN (uses metadata for ownership checks) ---
  // For endpoints that search/filter entities:
  //
  // async searchAction(sandboxId: string, requestDto: any): Promise<any> {
  //   const metadata = this.sandboxService.getMetadata(sandboxId);
  //   const { filterField, relatedEntityKey } = requestDto.payload;
  //
  //   const results = this.sandboxService.findEntities(sandboxId, 'discoveredEntityType',
  //     (entity: any) => {
  //       if (!filterField || entity.filterField !== filterField) return false;
  //       // Use metadata for cross-entity ownership check
  //       if (relatedEntityKey) {
  //         const relations = metadata.parentChildRelations.get(entity.rootEntityKey) || {};
  //         const childKeys = relations['relatedType'] || [];
  //         if (!childKeys.includes(relatedEntityKey)) return false;
  //       }
  //       return true;
  //     },
  //   );
  //
  //   return {
  //     payload: {
  //       items: results.map(e => this.toSearchItem(e)),
  //       moreData: false,
  //       tokenType: null,
  //     },
  //     exception: null,
  //     messages: null,
  //     executionTime: 0.0,
  //   };
  // }
  //
  // --- SINGLE ENTITY LOOKUP PATTERN ---
  // For endpoints that fetch a specific entity by ID:
  //
  // async lookupAction(sandboxId: string, requestDto: any): Promise<any> {
  //   const { entityKey } = requestDto.payload;
  //   const entity = this.sandboxService.getEntity(sandboxId, 'discoveredEntityType', entityKey);
  //
  //   if (!entity) {
  //     return { payload: null, exception: { message: 'Not found' }, executionTime: 0.0, messages: null };
  //   }
  //
  //   return {
  //     payload: this.toDetailResponse(entity),
  //     exception: null,
  //     executionTime: 0.0,
  //     messages: null,
  //   };
  // }
  //
  // --- CROSS-ENTITY AGGREGATION PATTERN (METADATA-DRIVEN) ---
  // For endpoints that aggregate data across entity types:
  // Uses dynamic metadata structures instead of hardcoded entity type references.
  //
  // async aggregateAction(sandboxId: string, requestDto: any): Promise<any> {
  //   const entities = this.sandboxService.getEntities(sandboxId);
  //   const metadata = this.sandboxService.getMetadata(sandboxId);
  //   const { rootEntityKey, skipChildType } = requestDto.payload;
  //
  //   // Use parentChildRelations to find child entity keys dynamically
  //   const relations = metadata.parentChildRelations.get(rootEntityKey) || {};
  //
  //   // Build product groups dynamically based on discovered child types
  //   const productGroups = [];
  //   for (const [childType, childKeys] of Object.entries(relations)) {
  //     // Support request-driven filtering (e.g., skip certain child types)
  //     if (skipChildType === childType) continue;
  //
  //     const childEntities = childKeys
  //       .map(k => (entities[childType] as Map<string, any>)?.get(k))
  //       .filter(Boolean);
  //
  //     // Use typeGroupings for this child type if available
  //     const typeMap = metadata.typeGroupings[childType];
  //     // Use preComputedViews if available
  //     const viewMap = metadata.preComputedViews[childType + 'Positions'];
  //
  //     // Group entities by type and build product group response
  //     // ...
  //   }
  //
  //   return {
  //     payload: { productGroups },
  //     exception: null,
  //     messages: null,
  //     executionTime: 0.0,
  //   };
  // }
  //
  // --- DATE RANGE FILTERING PATTERN ---
  // For endpoints that filter by date range:
  //
  // async listByDateAction(sandboxId: string, requestDto: any): Promise<any> {
  //   const { parentKey, dateFrom, dateTo } = requestDto.payload;
  //   let results = this.sandboxService.findEntities(sandboxId, 'childEntityType',
  //     (entity: any) => entity.parentKey === parentKey,
  //   );
  //   if (dateFrom) results = results.filter(e => e.transactionDate >= dateFrom);
  //   if (dateTo) results = results.filter(e => e.transactionDate <= dateTo);
  //   // ... build response
  // }
  //
  // --- RELATED ENTITY LOOKUP PATTERN ---
  // When filtering by a key, also check related entity fields:
  //
  // async relatedLookupAction(sandboxId: string, requestDto: any): Promise<any> {
  //   const { lookupKey, dateFrom, dateTo } = requestDto.payload;
  //   const parentEntity = this.sandboxService.getEntity(sandboxId, 'parentType', lookupKey);
  //   const relatedKey = parentEntity?.relatedEntityKey;
  //   let results = this.sandboxService.findEntities(sandboxId, 'childType',
  //     (child: any) => child.parentKey === lookupKey ||
  //       (relatedKey && child.parentKey === relatedKey),
  //   );
  //   // ... optional date filtering, build response
  // }
  //
  // --- RESPONSE MAPPER METHODS ---
  // Private methods that map entity fields to the API response format.
  // These MUST match the generated response DTO for each endpoint exactly.
  // ONLY include fields that appear in this specific endpoint's response sample.
  //
  // CRITICAL RULE: Never reference entity fields that come from other endpoints.
  // The response DTO is the source of truth — if a field is not in the response DTO,
  // it must NOT appear in the mapper.
  //
  // CORRECT — fields from THIS endpoint's response only:
  // private toDetailResponse(entity: any): {{Action}}PayloadDto {
  //   return {
  //     primaryKey: entity.primaryKey,
  //     status: entity.status,          // Core field present in this response
  //     name: entity.name,              // Core field present in this response
  //     // Use ?? ONLY for fields legitimately optional in THIS endpoint's contract:
  //     optionalField: entity.optionalField ?? null,
  //   };
  // }
  //
  // WRONG — includes field from another endpoint:
  // private toDetailResponse(entity: any): any {
  //   return {
  //     primaryKey: entity.primaryKey,
  //     financialBalance: entity.financialBalance ?? null,  // PHANTOM — from fetchFinancialData only!
  //   };
  // }
  //
  // CONDITIONAL FIELD INCLUSION: Only include optional fields when they have values:
  // private toTransactionItem(item: any): any {
  //   const result: any = { id: item.id, amount: item.amount };
  //   if (item.currency !== undefined) result.currency = item.currency;
  //   if (item.regionCode) result.regionCode = item.regionCode;
  //   return result;
  // }
  //
  // TYPE CONVERSION: Convert entity types to match API response format:
  // private toSearchItem(entity: any): any {
  //   return {
  //     entityCode: parseFloat(entity.entityCode),  // string → number
  //     name: entity.name,
  //   };
  // }
}
```

**Response builder rules:**
1. **Request parameters drive behavior** - Extract filter/lookup values from `requestDto.payload`
2. **Entity queries** - Use `sandboxService.findEntities()` for searches, `sandboxService.getEntity()` for lookups
3. **Metadata-driven aggregation** - Use `sandboxService.getMetadata()` for cross-entity lookups via `parentChildRelations`, type grouping via `typeGroupings`, and pre-computed views via `preComputedViews`
4. **Exact response format** - The returned JSON must match the original API response structure exactly (field names, nesting, envelope)
5. **Computed fields** - `total`, `listCount`, `moreData`, `executionTime` are computed at response time from the query results
6. **Graceful missing data** - Return empty arrays/null fields for missing entities, not HTTP errors (unless the original API returns errors for missing data)
7. **Response mapper patterns** - Use `?? defaultValue` ONLY for fields legitimately optional in THIS endpoint's API contract. Do NOT use `??` to silently cover fields merged from other endpoints. Use `parseFloat()` for type conversions where needed.
8. **Date range filtering** - Filter entities by comparing date strings from request parameters
9. **Response DTO as source of truth** - Every response mapper must return data matching its endpoint's response DTO. If a field is not in the response DTO, it must NOT appear in the mapper. The response DTO is derived from the actual sample response for that specific endpoint.
</controller_service_template>

<controller_dto_template>
For each endpoint action, generate request and response DTOs from the parsed JSON structures:

```typescript
// src/controllers/{{controller}}/dto/{{action}}-request.dto.ts
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';
import { IsString, IsNumber, IsBoolean, IsOptional, IsArray, ValidateNested } from 'class-validator';
import { Type } from 'class-transformer';

// Generate DTO class with properties matching the request payload structure:
//
// export class {{Action}}RequestDto {
//   @ApiProperty({ description: '...', example: '...' })
//   @IsString()
//   fieldName: string;
//
//   @ApiPropertyOptional({ description: '...' })
//   @IsOptional()
//   @IsNumber()
//   optionalField?: number;
//
//   @ApiProperty({ type: NestedDto })
//   @ValidateNested()
//   @Type(() => NestedDto)
//   nestedField: NestedDto;
// }
```

**Request DTO generation rules:**
1. Every field from the sample request JSON becomes a DTO property
2. Use `@ApiProperty()` with `example` values from the sample data
3. Use `@ApiPropertyOptional()` for fields that are `null` in the sample — type as `any` and add `// TODO: verify actual type`
4. Create separate DTO classes for nested objects
5. Use `@Type(() => NestedDto)` for class-transformer to handle nested objects
6. Use the exact field names from the API request (preserve casing)
7. Default all fields to `@IsOptional()` / `@ApiPropertyOptional()` unless the field is the primary lookup key or explicitly appears as non-null in every available sample

```typescript
// src/controllers/{{controller}}/dto/{{action}}-response.dto.ts
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';

// Generate response DTO class with properties matching the response payload structure.
// CRITICAL: Only include fields that appear in THIS specific endpoint's sample response.
// Do NOT include fields from other endpoints that share the same entity type.
//
// export class {{Action}}ResponseDto {
//   @ApiProperty({ description: 'Response payload' })
//   payload: {{Action}}PayloadDto;
//
//   @ApiPropertyOptional()
//   exception: any;
//
//   @ApiPropertyOptional()
//   messages: any;
//
//   @ApiProperty({ example: 0.0 })
//   executionTime: number;
// }
//
// // Nested payload DTO — fields come ONLY from this endpoint's response sample
// export class {{Action}}PayloadDto {
//   @ApiProperty({ type: String, example: '...' })
//   fieldFromThisEndpoint: string;
//
//   // For nested objects, create typed sub-DTOs (not `any`):
//   @ApiProperty({ type: {{NestedObject}}Dto })
//   nestedField: {{NestedObject}}Dto;
//
//   // For null values in the sample — flag for verification:
//   @ApiPropertyOptional({ type: Object })
//   nullFieldInSample: any; // TODO: verify actual type from API schema
// }
//
// // Sub-DTOs for nested structures (e.g., limits, security, mccGroups)
// // MUST have typed fields matching the actual nested structure in the sample:
// export class {{NestedObject}}Dto {
//   @ApiProperty({ type: Boolean })
//   fieldA: boolean;
//
//   @ApiPropertyOptional({ type: String })
//   fieldB?: string;
// }
```

**Response DTO generation rules:**
1. Every field from the sample response JSON `payload` becomes a DTO property
2. Use `@ApiProperty()` with `example` values from the sample data
3. For `null` values: type as `any` and add `// TODO: verify actual type` comment
4. For nested objects (e.g., `limits`, `security`, `mccGroups`), create separate sub-DTO classes with ALL fields from the nested structure — NEVER type as `any`
5. Use the exact field names from the API response (preserve casing)
6. ONLY include fields present in THIS endpoint's response — never fields from other endpoints sharing the same entity
7. The response DTO is the source of truth for what the endpoint returns — response mappers must match it exactly
</controller_dto_template>
