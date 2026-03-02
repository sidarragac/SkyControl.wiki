# General Rules
### Imports
- External imports go first.
- Internal imports go after the external imports.
- Put a comment before each block of imports to indicate if its external or internal imports.
- Organize imports alphabetically.
### Typing
- Type all functions: parameters and return type.
- Type all domain-related code, such as interfaces, DTOs, and API contracts.
- Don't type local variables inside functions that TypeScript can infer its type automatically.
- Definitions of reusable types go in the src/types directory.
### Environment Variables
- All environment variables go in the .env file.
### Seeders
- Name the seeder files using camel case.
### File headers
- Write your name in the header of every file you modify as an authorship validation.

# Routes
- Associate a view to each route.
- Do not write logic inside the routes file.
- Follow the same structure for all routes.

# Services
- Use services as a bridge between the store and the view.
- Use DTOs to modify the store when creating or updating registries.

# Stores
- Use Pinia in the store files to save information in local storage.

# Views
- Define every view as a Single File Component.
- The structure of the view files is: script -> template -> style.
- Refs in the script section go below the imports.
- Do not define reusable code inside a view. Use a util for this instead.
- Do not call a store from a view.
- Use the layout in App.vue except for views that do not require the elements of this layout.

# Components
- Reusable blocks of UI should be converted into components.
