Waist is the system which marshals communication between the engine and gameplay components across the [WebAssembly Component Model](https://component-model.bytecodealliance.org/).

- Issue label: [<kbd>Where: Waist</kbd>](https://github.com/CAD97/pyrr/labels/Where%3A%20Waist)

# Overview

Waist has essentially *three* worlds to consider: 1) the engine code (the "host"), 2) the component code (the "guest"), and 3) the WIT (Wasm Interface Type) IDL for the communication bridge. Because WIT and the component model are standards-track, there is existing tooling for creating guest components based on a "world" defined in WIT which we build on top of (e.g. [cargo-component](https://github.com/bytecodealliance/cargo-component) (Rust), [jco](https://github.com/bytecodealliance/jco) (JavaScript), and [componentize-py](https://github.com/bytecodealliance/componentize-py) (Python)). The described interface (and thus generated API) is higher-level than that of C FFI, but is still necessarily a bit awkward compared to a language native API.

We use the WIT format as our data model source of truth, and generate both the host and guest support code from it. Any guest language which has support for building wasm components from WIT IDL will function, but those directly supported by Waist will get a better feeling API.