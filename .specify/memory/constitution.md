<!--
SYNC IMPACT REPORT
- Version change: UNVERSIONED → 1.0.0
- Added principles: Learning-First, Scope Consciousness, Testing Non-Negotiable, Rust Standards, Comments & Documentation, Simplicity & Clarity, Iterative Knowledge
- Added sections: Rust Development Standards, Testing Requirements, Documentation Standards, Feature Scope & Roadmap, Code Review Criteria
- All templates aligned with new constitution
-->

# Browser Learning Constitution

## Core Principles

### I. Learning-First
The primary goal of this project is to understand how browsers work through building. Every feature, refactor, and decision must serve this learning objective. Features that don't deepen understanding of browser internals should be deferred or added to the roadmap. When a complex feature would obscure the learning path, suggest toning down scope in favor of foundational knowledge.

**Rationale**: A browser is complex; understanding beats completeness. Building incrementally with clear mental models prevents cargo-cult code and technical debt that obscures learning.

### II. Scope Consciousness
Feature scope will remain tight and deliberately limited. When proposed scope exceeds what can be learned in a reasonable iteration, the project MUST suggest narrowing the feature and adding the deferred scope to a roadmap document. This ensures each step builds on prior knowledge without overwhelming scope.

**Rationale**: Learning requires iteration; unfinished large features create confusion and incomplete understanding. Narrow, finished features compound into systems.

### III. Testing Non-Negotiable (NON-NEGOTIABLE)
Every substantial code snippet must have accompanying tests. Tests are required for:
- All public functions and methods
- Core algorithms and logic
- Integration points between modules
- Any code that would break silently if modified

Tests must be clear and readable—they serve as both validation and documentation of expected behavior. Write tests alongside implementation, not after.

**Rationale**: Tests catch bugs, prevent regressions, and document intent. In learning code, tests teach correctness through counterexample. Tests are not optional.

### IV. Comments & Documentation (NON-NEGOTIABLE)
Every function and logic block must have explanatory comments. Comments must explain:
- **What the code does** (if not obvious from reading)
- **Why this approach** (reasoning, browser concepts being illustrated)
- **Edge cases and assumptions** (what breaks if X changes?)

Inline comments are required for non-obvious logic. Doc comments (/// in Rust) are required for all public APIs. Comments teach; they are not luxuries.

**Rationale**: A future reader—including yourself—won't remember why you wrote this. Comments capture the learning; code without explanation is cargo-cult code. Learning projects especially require this.

### V. Rust Standards
All code must follow idiomatic Rust conventions and industry-standard practices. This includes:
- Proper error handling (Result types, ? operator)
- Ownership and borrowing patterns correctly applied
- Module organization and visibility rules
- Use of standard library and established crates (not reinventing wheels)
- Idiomatic naming (snake_case for functions/variables, CamelCase for types)

**Rationale**: Learning Rust properly while building a browser ensures both the project and the programmer benefit from language idioms.

### VI. Simplicity & Clarity Over Optimization
Code should be simple, readable, and understandable to a learner. Premature optimization or overly clever implementations are forbidden. Explicit is better than implicit. Avoid tricks; clarity wins.

**Rationale**: Clarity enables learning; optimization without understanding creates hidden complexity.

### VII. Iterative Knowledge Building
Each task must include or reference learning context: what concept it teaches, what browser mechanism it illustrates, and how it connects to prior work. Task descriptions should explain the learning goal, not just the feature.

**Rationale**: Passive code review doesn't equal understanding. Intentional knowledge artifacts ensure learning compounds across iterations.

## Rust Development Standards

All Rust code MUST adhere to:
- `cargo fmt` formatting (enforced)
- `cargo clippy` lints passing (enforced)
- Standard library idioms (prefer `std::` over reinvention)
- Clear error types using `Result<T, E>` or `anyhow::Result<T>`
- Meaningful variable and function names (no single-letter vars except loop indices)

No exceptions for "learning code"—idiomatic Rust *is* part of the learning goal.

## Testing Requirements

Every substantial code snippet must have tests. Tests are required for:
- All public API functions
- Core algorithms and parsing logic
- Integration between modules
- Browser behavior validation

Test structure in Rust:
```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Test name describes what is being validated
    #[test]
    fn test_tokenizer_extracts_tag_correctly() {
        // Arrange: Set up input
        let input = "<div>";
        
        // Act: Call the function
        let tokens = tokenize(input);
        
        // Assert: Verify expected behavior
        assert_eq!(tokens.len(), 1);
        assert_eq!(tokens[0], Token::StartTag("div".into()));
    }

    #[test]
    fn test_tokenizer_rejects_malformed_tags() {
        let input = "<div";
        let result = tokenize_strict(input);
        assert!(result.is_err());
    }
}
```

Tests clarify intent. Bad test = unclear code. Write tests that read like specifications.

## Documentation Standards

All functions, methods, and logic blocks require comments:

**Doc comments for public APIs** (use /// in Rust):
```rust
/// Tokenizes HTML into a stream of tokens.
///
/// This function breaks raw HTML into StartTag, EndTag, Text, and other token types.
/// It is the first step in parsing HTML—the tokenizer feeds tokens to the parser.
///
/// # Arguments
/// * `html` - Raw HTML string to tokenize
///
/// # Returns
/// A Vec of tokens in the order they appear
///
/// # Example
/// ```
/// let tokens = tokenize("<p>hello</p>");
/// assert_eq!(tokens[0], Token::StartTag("p".into()));
/// ```
pub fn tokenize(html: &str) -> Vec<Token> {
    // Implementation...
}
```

**Inline comments for non-obvious logic**:
```rust
// We loop backwards to match closing tags with opening tags correctly.
// A closing tag pops from the stack; we need LIFO (stack) semantics.
for tag in closing_tags.iter().rev() {
    if tag_stack.is_empty() {
        return Err(ParseError::UnmatchedClosing);
    }
    // ...
}
```

Comments explain *why* and *what*, not just *what*. If code is clear, the comment teaches the browser concept or reasoning.

## Feature Scope & Roadmap

When feature scope would exceed learning capacity:

1. **Identify the core learning objective**—what must you understand?
2. **Narrow to core only**—smallest version that teaches the concept
3. **Document roadmap**—record deferred scope in `ROADMAP.md`
4. **Proceed with narrowed feature**—finish it fully, test it, document it

Example: "Full DOM parser is too big. Start with HTML tokenizer for a minimal subset, fully tested and commented. Defer parser tree and attribute handling to roadmap."

## Code Review Criteria

Pull requests must satisfy all of the following:
- **Tests**: Are all substantial changes covered by tests? Do tests validate the feature?
- **Comments**: Does every function have a doc comment? Do non-obvious logic blocks have inline comments?
- **Learning clarity**: What browser concept does this teach? Task description explains the goal.
- **Rust idioms**: Does it follow Rust best practices?
- **Scope fit**: Does this stay within agreed scope?
- **Simplicity**: Understandable to a learner without undocumented context?

Failing any criterion = request changes before merge.

## Governance

This constitution is the source of truth. All code, PRs, and decisions align with these principles. When a principle conflicts with a deadline, the principle wins—scope adjusts.

**Amendment process**: Propose amendments as GitHub issues with rationale.

**Compliance review**: Each PR references which principles it upholds and confirms test coverage and comment requirements are met.

**Version**: 1.0.0 | **Ratified**: 2026-06-06 | **Last Amended**: 2026-06-06
