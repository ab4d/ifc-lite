# IFC-Lite for .NET — AB4D fork

This is a fork of [IFC-Lite](https://github.com/LTplus-AG/ifc-lite), maintained
for direct access to IFC mesh geometry from .NET applications. The original
project provides the Rust IFC parser and geometry engine; this fork adds a
C-compatible streaming interface that .NET can call through P/Invoke or
unmanaged function pointers.

The native library can be used by the
[Ab4d.SharpEngine.IfcLight NuGet package](https://www.nuget.org/packages/Ab4d.SharpEngine.IfcLight/)
to import IFC geometry into AB4D SharpEngine.

## See the importer in action

Run [Ab4d.SharpEngine.Samples](https://github.com/ab4d/Ab4d.SharpEngine.Samples)
and open **3D model importers / IFC and BIM importer**.

## Fork changes and branches

The `net-interop-v16.0.0` branch is based on upstream release `v16.0.0`
(Rust workspace version `33.0.0`). Earlier branches, such as
`ab4d/net-interop-v12.2.0`, track older upstream releases.
Its .NET integration is implemented in
[`rust/ffi/src/geometry_interop.rs`](rust/ffi/src/geometry_interop.rs), connected to the existing
FFI crate through [`rust/ffi/src/lib.rs`](rust/ffi/src/lib.rs).

The changes add:

- **Streaming mesh access:** `geometry_processor_new`,
  `geometry_processor_process_adaptive`, and `geometry_processor_free` provide
  a processor handle and callbacks for batches of geometry. Mesh positions,
  normals, and triangle indices are exposed as native arrays, avoiding JSON
  serialization of geometry.
- **Element information:** each mesh descriptor carries its EXPRESS ID, the
  EXPRESS ID of the source geometry item (`geometry_item_id`, or 0 when absent),
  IFC type, GlobalId, name, presentation layer, material name
  (`material_name_ptr`), properties JSON, and RGBA colour. One element can be
  delivered as several meshes (for example a window frame and its glass), which
  share the element's EXPRESS ID but differ in geometry item, material and colour.
- **Coordinate information:** mesh descriptors include the three `f64` origin
  components and six `f32` local bounds components. A model metadata callback
  supplies coordinate-space, origin-shift, unit-scale, and available site and
  building transforms.
- **Processing options:** callers can select opening filtering, initial and
  subsequent batch sizes, first-batch prioritization, property and layer
  inclusion, and tessellation quality.
- **Current pipeline integration:** processing uses upstream's
  `ProcessingRequest` API and shared geometry worker pool, with Rust panic
  handling around the operation.
- **Engine version access:** `ifc_lite_version()` returns the Rust workspace
  version as a borrowed, null-terminated UTF-8 string.

Upstream's existing JSON-based `ifc_lite_parse*` and `ifc_lite_free` exports
remain available. This fork's additions adapt the upstream geometry pipeline
for native consumers; geometry generation continues to use the Rust engine.

## Build the native DLL

On Windows, install Rust and the Visual Studio C++ build tools, including the
Windows SDK. From the repository root, build the x64 DLL with:

```powershell
cargo +nightly build --profile server-release -p ifc-lite-ffi --target x86_64-pc-windows-msvc
```

Output:

```text
target/x86_64-pc-windows-msvc/server-release/ifc_lite_ffi.dll
```

The repository pins its upstream Rust toolchain in `rust-toolchain.toml`.
Omit `+nightly` to use that pinned toolchain instead of your installed nightly.
The native FFI build does not require the browser viewer or a WASM build.

Use the **server-release** profile: it enables panic unwinding so the FFI can
return an error rather than abort the .NET host on a recoverable Rust panic.
The ordinary `--release` build uses aborting panics and is refused by this crate.

The DLL architecture must match the .NET process. For x86, install the
`i686-pc-windows-msvc` Rust target and the corresponding Visual Studio tools,
then build with `--target i686-pc-windows-msvc` into its separate target directory.

## Native interop contract

Match the Rust `#[repr(C)]` structures and C calling convention in your managed
declarations. Rust `usize` corresponds to .NET `nuint` or `UIntPtr`, and native
pointers correspond to `IntPtr` or unsafe pointers. The mesh descriptor layout
includes the geometry item ID, material name, origin and bounds fields; keep
managed declarations in sync with the DLL you distribute.

All string pointers (`global_id_ptr`, `name_ptr`, `ifc_type_ptr`, `layer_ptr`,
`material_name_ptr`, `properties_json_ptr`) are never null. Absent values are
an empty C string, and absent properties are `{}`.

Some IFC types are not physical objects and are usually better not rendered:
`IfcOpeningElement`, `IfcOpeningStandardCase`, `IfcSpace`, `IfcSpatialZone`
and `IfcVirtualElement`. Their meshes are still delivered, and openings often
have a semi-transparent colour that tints the window or door that fills them.
Filter them by `ifc_type_ptr` in the managed importer. The upstream viewer
hides the same types by default.

Mesh arrays and UTF-8 strings are borrowed and valid only during each callback.
Copy the data before returning. Keep input buffers and callback delegates alive
until processing finishes. Callbacks run on a worker thread; catch managed
exceptions inside them. Free processor handles with `geometry_processor_free`.

The optional model metadata callback runs once **after** the mesh batches.
Absent local bounds are represented by six NaN values. Passing a null options
pointer uses the defaults, including properties and presentation layers;
passing a zero-initialized options struct disables those two features.

The branch's upstream release version is `16.0.0`, while the Rust workspace
version is `33.0.0`. Upstream tracks Rust-only breaking changes through
[`rust-major-offset.json`](rust-major-offset.json), so these versions can differ.
`ifc_lite_version()` reports the Rust engine version; copy its UTF-8 string
before unloading the DLL and do not free the returned pointer.

## Upstream documentation and attribution

For the original project's capabilities, architecture, browser viewer, CLI,
and development workflow, see:

- [Original IFC-Lite repository](https://github.com/LTplus-AG/ifc-lite)
- [IFC-Lite documentation](https://www.ifclite.dev/)
- [Documentation in this checkout](docs/)

The IFC parser and geometry engine are the work of the IFC-Lite contributors.
The .NET mesh interop additions are by Andrej Benedik / AB4D.

## License

This fork retains the upstream [Mozilla Public License 2.0](LICENSE).
Preserve applicable copyright and license notices and comply with the MPL-2.0
requirements when distributing covered source files and modifications.
