# Optional Dependencies

## Goal

A dependency of an optional type resolves to the value of its definition or its override, as any other dependency does.

## Motivation

This is a bug: such a dependency always resolves to `nil`, without a warning or a trap. Its definition and its overrides are never called. Nothing documents this as intended.

## Requirements

- It resolves to the value of its definition, or of an override if there is one. This includes value types such as `Int?`.
- Resolving it again returns the same instance.
- A definition or an override that returns `nil` resolves to `nil`.

## References

- **Cause**: `cachedInstance(for:)` in `Sources/SnapDependencies/Dependencies+Container.swift` looks up the instance with `instances[key] as? Dependency`. Without a cached instance, the lookup is `nil`. Casting it to an optional type succeeds with `nil` as the value, which counts as a cached instance. `commit(_:for:expecting:)` has the same cast.
- **Reproduction**: on `4a73058`, each of these resolves to `nil`:
  - `var service: Service? { Service() }`
  - an override of a dependency of type `Service?` that returns a `Service`
  - `var number: Int? { 5 }`
- **Tried fix**: checking that an instance is cached before casting it. It is needed in both places, since fixing only the first one changes no result. With both, a copy of the package met each requirement, also with 200 parallel calls, and its existing tests passed.
