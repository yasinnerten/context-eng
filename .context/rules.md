# Project Rules & Conventions

## Code Style

### Naming Conventions
- **Variables**: `camelCase` for JavaScript/TypeScript, `snake_case` for Python
- **Constants**: `UPPER_SNAKE_CASE`
- **Classes**: `PascalCase`
- **Files**: `kebab-case.js` or match language conventions
- **Functions**: Descriptive verbs (e.g., `getUserData`, `calculateTotal`)

### Code Structure
```javascript
// Example structure for functions
/**
 * Brief description
 * @param {type} paramName - Description
 * @returns {type} Description
 */
function functionName(paramName) {
    // Validation
    if (!paramName) throw new Error('paramName is required');
    
    // Main logic
    const result = processData(paramName);
    
    // Return
    return result;
}
```

## Must Follow

### General
- ✅ Use meaningful variable names (avoid `x`, `temp`, `data` without context)
- ✅ Write modular, single-responsibility functions
- ✅ Add error handling for external dependencies (API, DB, file system)
- ✅ Document complex algorithms with inline comments
- ✅ Keep functions under 50 lines (extract if longer)
- ✅ Use consistent indentation (2 or 4 spaces)

### Security
- ✅ Never commit sensitive data (API keys, passwords)
- ✅ Validate and sanitize all user inputs
- ✅ Use environment variables for configuration
- ✅ Implement proper authentication/authorization

### Testing
- ✅ Write tests for all business logic
- ✅ Aim for >80% code coverage
- ✅ Use descriptive test names: `should_return_error_when_input_is_invalid`
- ✅ Follow AAA pattern: Arrange, Act, Assert

### Version Control
- ✅ Write clear commit messages: `feat:`, `fix:`, `docs:`, `refactor:`
- ✅ Keep commits atomic (one logical change per commit)
- ✅ Update documentation when changing functionality

## Forbidden

### Anti-Patterns
- ❌ Hardcoded credentials or API keys
- ❌ Console.log/print statements in production code
- ❌ Unused imports or dead code
- ❌ Magic numbers without constants or explanation
- ❌ Deeply nested conditionals (>3 levels)
- ❌ God objects/functions (doing too much)
- ❌ Global variables (unless absolutely necessary)

### Bad Practices
- ❌ Catching exceptions without handling them
- ❌ Ignoring linter warnings
- ❌ Copy-pasting code without refactoring
- ❌ Mixing concerns in single file/function
- ❌ Using `any` type in TypeScript (use specific types)

## Design Patterns to Use

### Preferred Patterns
1. **Factory Pattern**: For object creation
2. **Singleton**: For single instances (DB connections, loggers)
3. **Observer**: For event-driven architecture
4. **Strategy**: For interchangeable algorithms
5. **Dependency Injection**: For testability

## Error Handling Strategy

```javascript
// Good: Specific error handling
try {
    const data = await fetchData();
    return processData(data);
} catch (error) {
    if (error.code === 'NETWORK_ERROR') {
        logger.error('Network failed:', error);
        throw new NetworkError('Failed to fetch data');
    }
    throw error; // Re-throw unknown errors
}

// Bad: Silent failures
try {
    const data = await fetchData();
} catch (error) {
    // Ignoring error
}
```

## Performance Guidelines

- Avoid premature optimization
- Profile before optimizing
- Cache expensive computations
- Use lazy loading for large resources
- Implement pagination for large datasets

## Documentation Requirements

- README.md with setup instructions
- API documentation for public functions
- Architecture decisions in `.context/decisions.md`
- Inline comments for non-obvious code
