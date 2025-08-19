# Rule: Standard Dependencies and Technology Stack
## Goal
To define the standard dependencies and tools used across projects to maintain consistency and reduce decision fatigue.

## Frontend Stack

### Core Dependencies
```json
{
  "react": "^18.0.0",
  "typescript": "^5.0.0",
  "next": "^14.0.0" // or "vite": "^5.0.0" for Vite projects
}
```

### UI and Styling
```json
{
  "tailwindcss": "^3.0.0",
  "@tailwindcss/forms": "^0.5.0",
  "@radix-ui/components": "^1.1.1",
  "lucide-react": "^0.400.0", // Icons
  "clsx": "^2.0.0", // Conditional classes
  "framer-motion": "^11.0.0" // Animations (when needed)
}
```
Prefer always pre-built components from shadcn/ui library. Only if you can't find a component suitable for your case in shadcn library you should develop your own from scratch. 

Pre-built component = consistent design and components

### Forms and Validation
```json
{
  "react-hook-form": "^7.0.0",
  "zod": "^3.0.0",
  "@hookform/resolvers": "^3.0.0"
}
```

### State Management
```json
{
  "zustand": "^4.0.0", // Preferred for simple state
  "@reduxjs/toolkit": "^2.0.0" // For complex state management
}
```
Always prefer createing context with React pre-built useContext hooks

### HTTP Client
```json
{
  "axios": "^1.0.0", // or native fetch with custom wrapper
  "react-query": "^3.0.0" // For server state management
}
```

## Backend Stack

### Core Dependencies
```json
{
  "express": "^4.0.0",
  "typescript": "^5.0.0",
  "cors": "^2.0.0",
  "helmet": "^7.0.0",
  "compression": "^1.0.0"
}
```

### Database
```json
{
  "typeorm": "^5.0.0", // Preferred ORM
  "pg": "^8.0.0", // PostgreSQL driver
  "@types/pg": "^8.0.0"
}
```

### Authentication
```json
{
  "jsonwebtoken": "^9.0.0",
  "bcryptjs": "^2.0.0",
  "@types/jsonwebtoken": "^9.0.0",
  "@types/bcryptjs": "^2.0.0"
}
```

### Validation
```json
{
  "zod": "^3.0.0", // Share schemas with frontend
  "express-validator": "^7.0.0"
}
```

## Development Tools

### Testing
```json
{
  "jest": "^29.0.0",
  "@testing-library/react": "^14.0.0",
  "@testing-library/jest-dom": "^6.0.0",
  "supertest": "^6.0.0" // For API testing
}
```

### Linting and Formatting
```json
{
  "eslint": "^8.0.0",
  "prettier": "^3.0.0",
  "@typescript-eslint/eslint-plugin": "^6.0.0",
  "@typescript-eslint/parser": "^6.0.0"
}
```

## Dependency Selection Principles
1. **Prefer established libraries** with good documentation and community support
2. **Avoid bleeding-edge packages** unless absolutely necessary
3. **Keep bundle size in mind** - prefer lighter alternatives when functionality is equivalent
4. **Use TypeScript-first libraries** when available
5. **Stick to the stack** - don't introduce new dependencies without strong justification

