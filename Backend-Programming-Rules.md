# General Rules
### Case and Naming
- Feature folders use plural names and group files by domain (aircrafts, airlines, users, manufacturers, auth).
- File names use kebab-case with NestJS suffixes:
	- *.controller.ts
	- *.service.ts
	- *.module.ts
	- create-*.dto.ts
	- update-*.dto.ts
	- *.entity.ts
- Classes, interfaces, and type aliases use PascalCase.
- Variables and functions use camelCase.

### Imports
- External imports go first.
- Internal imports go after external imports.
- Keep one blank line between import blocks.
- Add import block comments:
	- // External imports
	- // Internal imports
- Prefer type-only imports when importing only types.

### Typing
- Type all function parameters and return types explicitly.
- Use Promise<T> return types for async controller and service methods.
- Put reusable domain unions and aliases in src/types.
- Put shared interfaces in src/interfaces.

### File Headers and Exports
- Keep an authorship header when the file already uses one (for example: Developed by ...).
- Do not use default exports.

## Project Structure
- Follow a feature-based module structure.
- Each feature should contain:
	- module
	- controller
	- service
	- dto
	- entities
- Register feature modules in AppModule.
- Keep cross-feature dependencies at module/service level.

## Bootstrap and Global Config
- Keep the global API prefix as api.
- Configure CORS explicitly with allowed frontend origins.
- Use ValidationPipe globally with:
	- whitelist: true
	- forbidNonWhitelisted: true
	- transform: true

## Controllers
- Keep controllers thin: route mapping and request/response orchestration only.
- Do not place domain/business logic in controllers.
- Use Nest decorators consistently: @Controller, @Get, @Post, @Patch, @Delete, @Param, @Body.
- Delegate all business work to the corresponding service.
- Keep explicit response types in method signatures.
- Apply guards at controller or route level for protected endpoints.

## Services
- Place business rules and validations in services.
- Use constructor injection for dependencies.
- Use TypeORM repositories via @InjectRepository in services.
- Validate entity existence before update/remove operations.
- Throw Nest HTTP exceptions when business rules fail (NotFoundException, ConflictException, UnauthorizedException, BadRequestException).
- Keep private helper methods for repeated lookup logic.

## DTOs and Validation
- Use class-based DTOs for all input contracts.
- Validate DTO fields with class-validator decorators.
- Use class-transformer @Type for runtime conversion (for example Date and Number).
- Keep update DTOs as PartialType(createDto).
- Keep DTOs focused on API payload shape, not persistence logic.

## Entities and Persistence
- Use TypeORM decorators for all entities and columns.
- Use UUID primary keys with @PrimaryGeneratedColumn('uuid').
- Define explicit column constraints (length, unique, nullable, type).
- Include createdAt and updatedAt timestamps with TypeORM date decorators.
- Define relationships explicitly (ManyToOne, OneToMany, JoinColumn) and keep relation typing strict.

## Authentication and Authorization
- Keep auth behavior inside the auth module (controller, service, guard, constants, DTOs).
- Use JWT via JwtModule and JwtService.
- Keep token extraction in guard helpers (Bearer token from Authorization header).
- Attach validated JWT payload to request.user in the guard.
- Keep protected routes behind AuthGuard.

## Error Handling
- Prefer framework exceptions over manual error responses.
- Use clear and domain-specific error messages.
- Fail fast on invalid references (for example missing related entities).

## Formatting and Tooling
- Follow ESLint + Prettier rules configured in the backend project.
- Keep single quotes and trailing commas according to Prettier config.
- Keep imports and declarations readable and consistent across modules.

