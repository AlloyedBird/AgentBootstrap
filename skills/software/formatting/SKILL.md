# Software Formatting Standards

Acme Robotics follows standard Java naming and formatting
conventions with the following specifications.

## Indentation

- Use tabs for indentation.
- Use a tab display width of four spaces.
- Do not mix tabs and spaces for indentation.
- Remove trailing whitespace.
- End files with a newline.

## Braces

Use K&R brace placement exclusively.

Opening braces must appear on the same line as their associated
declaration or control statement.

Always use braces for control statements, including single-line
operations.

```java
if (enabled) {
	motor.setPower(power);
} else {
	motor.setPower(0);
}
```

## Naming Conventions

| Element | Convention |
|---------|------------|
| Classes | PascalCase |
| Interfaces | PascalCase |
| Enums | PascalCase |
| Methods | camelCase |
| Variables | camelCase |
| Parameters | camelCase |
| Constants | UPPER_SNAKE_CASE |
| Enum values | UPPER_SNAKE_CASE |
| Packages | lowercase |

Use descriptive and meaningful names. Avoid unnecessary
abbreviations and ambiguous identifiers.

## Line Length

Maintain a soft limit of 120 characters per line.

Wrap long expressions and method calls where doing so improves
readability.

## Whitespace

- Place spaces around binary operators.
- Place spaces after commas.
- Place a space between control keywords and opening parentheses.
- Do not place spaces between method names and parentheses.
- Separate logically distinct operations with blank lines.
- Avoid excessive consecutive blank lines.

## Imports

- Use explicit imports.
- Do not use wildcard imports.
- Remove unused imports.
- Organize imports alphabetically within their respective groups.
- Separate static imports from regular imports.

## Comments

Comment code unless its purpose and behavior are immediately
obvious.

Comments should explain:

- Intent and reasoning.
- Non-obvious implementation details.
- Mathematical operations and algorithms.
- Hardware-specific behavior.
- Workarounds and known limitations.
- Units, coordinate systems, and reference frames where relevant.

Avoid comments that simply restate the code.

Preserve existing explanatory comments unless they are inaccurate
or obsolete. Update comments alongside behavioral changes.

## Documentation

Use Javadoc for public classes, interfaces, constructors,
and methods.

Document relevant parameters, return values, exceptions,
side effects, and expected units.

## Example

```java
/**
 * Controls the drivetrain's maximum output power.
 */
public class DriveLimiter {
	private static final double MAX_POWER = 1.0;

	private double powerLimit = MAX_POWER;

	/**
	 * Updates the normalized drivetrain power limit.
	 *
	 * @param limit Requested power limit between 0.0 and 1.0
	 * @throws IllegalArgumentException If the limit is invalid
	 */
	public void setPowerLimit(double limit) {
		if (!Double.isFinite(limit) || limit < 0.0 || limit > MAX_POWER) {
			throw new IllegalArgumentException("Invalid power limit");
		}

		powerLimit = limit;
	}

	/**
	 * Returns the current normalized power limit.
	 *
	 * @return Current power limit
	 */
	public double getPowerLimit() {
		return powerLimit;
	}
}
```
