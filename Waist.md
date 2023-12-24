Waist is the system which marshals communication between the engine and gameplay components across the [WebAssembly Component Model](https://component-model.bytecodealliance.org/).

- Issue label: [<kbd>Where: Waist</kbd>](https://github.com/CAD97/pyrr/labels/Where%3A%20Waist)

# Overview

Waist has essentially *three* worlds to consider: 1) the engine code (the "host"), 2) the component code (the "guest"), and 3) the WIT (Wasm Interface Type) IDL for the communication bridge. Because WIT and the component model are standards-track, there is existing tooling for creating guest components based on a "world" defined in WIT which we build on top of (e.g. [cargo-component](https://github.com/bytecodealliance/cargo-component) (Rust), [jco](https://github.com/bytecodealliance/jco) (JavaScript), and [componentize-py](https://github.com/bytecodealliance/componentize-py) (Python)). The described interface (and thus generated API) is higher-level than that of C FFI, but is still necessarily a bit awkward compared to a language native API.

We use the WIT format as our data model source of truth, and generate both the host and guest support code from it. Any guest language which has support for building wasm components from WIT IDL will function, but those directly supported by Waist will get a better feeling API.

# WIT Extensions

## `alias-as`

WIT allows the definition of associated functionality (i.e. methods) on `resource`s. These are lowered to the component model with special names, e.g.

```wit
resource blob {
    constructor(init: list<u8>);
    write: func(bytes: list<u8>);
    read: func(n: u32) -> list<u8>;
    merge: static func(lhs: borrow<blob>, rhs: borrow<blob>) -> blob;
}
```

lowers into roughly

```wast
(export $blob "blob" (type (sub resource)))
(export "[constructor]blob" (func
  (param "init" (list u8))
  (result (own $blob))
))
(export "[method]blob.write" (func
  (param "self" (borrow $blob)) (param "bytes" (list u8))
))
(export "[method]blob.read" (func
  (param "self" (borrow $blob))
  (result (list u8))
))
(export "[static]blob.merge" (func
  (param "lhs" (borrow $blob)) (param "rhs" (borrow $blob))
  (result (own $blob))
))
```

but offers no such ability for `record` types. Despite the name mangling being described as an informal de-sugaring of the WAT, `%identifier`s don't permit writing these mangled names directly. As an alternative, we define a comment `/// alias-as: %[<what>]<type>.<func>` meant to be specially recognized and used by code generators to emit methods, static functions, and constructors.

As an example, the WIT

```wit
struct vec2f {
    x: float32,
    y: float32,
};
/// alias-as: %[constructor]vec2f
vec2f-new: func(x: float32, y: float32) -> vec2f;
/// alias-as: %[static]vec2f.splat
vec2f-splat: func(v: float32) -> vec2f;
/// alias-as: %[method]vec2f.length
vec2f-length: func(self: vec2f) -> float32;
```

would correspond to the C++

```rust
struct vec2f {
    float x;
    float y;
    vec2f(float x, float y);
    vec2f splat(float v);
    float length(this vec2f self);
};
vec2f vec2f_new(float x, float y);
vec2f vec2f_splat(float v);
vec2f vec2f_length(vec2f self);
```

`///` is conventionally used as a documentation comment, so already preserved and attached to the following item by many parsers. If recognized, it should be removed from the documentation. This is only an alias, and the standard name given in the WIT should still be bound as usual. The name which is decorated may optionally be marked as deprecated to direct users to the translated API.

If the special name cannot be translated for any reason, it should be skipped, not stripped from the documentation, and a warning provided. Even if it would be valid in the target language, generators should not translate special names if it is defined for a type from a different WIT package (different WIT interfaces within a package are accepted), if `[method]` functions don't have a first parameter of the decorated type, if `[constructor]` functions don't directly return the decorated type, or if the sugared name would overload another definition of that same name (potentially from a different `alias-as`). As a special case, name collisions may be errors and not warnings. If a special name is recognized and only not translated due to the special function kind not being supported by the target language, the warning may be skipped.

`alias-as` may be used for any user-defined type, not just `record`s. This includes `resource`, though the WIT native definitions that don't require `alias-as` should be preferred.

It is a deliberate choice that our aliases should not get compiled into the actual `.wasm` component, and only get propagated when looking directly at the textual WIT IDL, as we do not want to confuse any tooling expecting standard WIT components without our extensions.

## Operators

We define `[operator]` as a special name kind for overloading operators in languages where that is permitted. The allowed `[operator]` names are restricted to:

| alias-as name  | Rust trait           |
| -------------- | -------------------- |
| `-.this`       | `This: Neg`          |
| `!.this`       | `This: Not`          |
| `this.+.that`  | `This: Add<That>`    |
| `this.&.that`  | `This: BitAnd<That>` |
| `this.\|.that` | `This: BitOr<That>`  |
| `this.^.that`  | `This: BitXor<That>` |
| `this./.that`  | `This: Div<That>`    |
| `this.*.that`  | `This: Mul<That>`    |
| `this.%.that`  | `This: Rem<That>`    |
| `this.<<.that` | `This: Shl<That>`    |
| `this.>>.that` | `This: Shr<That>`    |
| `this.-.that`  | `This: Sub<That>`    |

The output type is determined by the decorated function item and can be any single type.

## Computed properties

We define `[get]type.field` and `[set]type.field` as a special name kind for properties, where field access syntax is sugar for calling a method with some functionality. For illustration, the WIT:

```wit
resource time-period {
    /// alias-as: %[get]time-period.hours
    get-hours: func() -> float64;
    /// alias-as: %[set]time-period.hours
    set-hours: func(value: float64);
}
```

might correspond to the TypeScript:

```ts
interface TimePeriod {
    getHours(): number;
    setHours(value: number): number;
    get hours(): number;
    set hours(value: number);
}
```

Note that this illustrates how `alias-as` is allowed within `resource`, and that it still requires naming the decorated type in this position. A `[get]` and `[set]` item may have the same name, but conflict with any other item with the name.

## Resource inheritance

The wasm component model has a concept of subtyping for resources. In the MVP, this is limited to `(type (sub resource))` and *cannot* be applied to user defined types yet. We want a way to shim this for Waist, but the exact mechanism is not yet decided.

The initial considered idea is that we recognize a special "upcast" shape like:

```wit
resource actor {
    /// alias-as: %[cast.up]actor.as.entity
    into-super: static func(actor) -> entity;
    /// alias-as: %[cast.up]actor.as.entity.borrow
    super: func() -> borrow<entity>;
}
```

Waist would then codegen the upcast function as a transmute, with Pyrr ensuring that the `(rep i32)` value can be validly used for exactly one entity cast to any of its implemented inheritance chain. This is the part with the most design uncertainty. This version allows upcasts to be free, but an alternative design places the annotation on the `resource` and imports the upcast implementation from the host into the guest component.