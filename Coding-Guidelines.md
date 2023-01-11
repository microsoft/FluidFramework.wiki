Fluid Framework does not strictly enforce any coding guidelines today, beyond our [configuration of ESLint](https://github.com/microsoft/FluidFramework/tree/main/common/build/eslint-config-fluid).
Please aim for consistency with the existing code, which loosely adheres to the [Coding Guidelines for TypeScript](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).

One notable exception to the TypeScript guidelines is that we _do_ prefer the `I` prefix for types which correspond to abstractions for objects which have private internal state that is interacted with through that abstraction.
This does not include classes but can include some (but not all) types declared with `interface` or `type`.