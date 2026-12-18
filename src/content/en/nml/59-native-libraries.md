---
title: Native Libraries
group: NML Modding
subgroup: Advanced & Publishing
icon: :PES5_BigBrain:
order: 48
---


# Native Libraries

NeoModLoader allows mods to include and use native code alongside their managed code. This can be used for compiled low-level functionality and for Unity Burst libraries.

## Folder structure

Place native libraries inside a folder named `Native` in the root of your mod. Inside `Native`, create a folder for each target platform:

```text
MyMod/
└── Native/
    ├── win/
    │   └── example.dll
    ├── osx/
    │   └── libexample.dylib
    ├── android/
    │   └── libexample.so
    ├── linux/
    │   └── libexample.so
    └── order.json
```

The platform folders are:

| Folder | Platform |
| --- | --- |
| `win` | Windows |
| `osx` | macOS |
| `android` | Android |
| `linux` | Linux |

as you can see, IOS isnt supported! attempting to load your mod on it will fail. 
Put each library in the folder for the platform it targets. NML loads every file it finds in the relevant platform folder, so that folder should contain only native library files using one of these extensions:

- `.dll`
- `.so`
- `.dylib`

Do not put other files in a platform folder. macOS `.bundle` libraries are not supported as folders; provide a supported library file instead.

## Loading order

You can provide a JSON file inside `Native` to specify the order in which libraries are loaded. Use an `Order` array containing the library names in the desired order:

```json
{
  "Order": [
    "one",
    "two",
    "three"
  ]
}
```

List libraries in dependency order: a library should appear after any libraries it depends on. The order file controls the load order; it does not make an otherwise invalid or missing library available.

## Unity Burst libraries

NML recognizes Burst libraries by their names: a library whose name contains `burst` is treated as a Burst library and is automatically loaded into Unity. NOTE: due to unity limitations, burst libraries are not supported on android. 

A regular native library must **not** contain `burst` in its name. Reserve `burst` in library names for libraries that should be handled as Burst libraries.
you can call burst functions normally, it is prefered to have a managed burst dll inside Assemblies which you are compiling in the unity editor with the burst library.

## Accessing native functions from C#

Use `NativeLibraryManager` in the `NeoModLoader.services` namespace to retrieve an exported native function as a delegate:

```csharp
using NeoModLoader.services;

// Define a delegate whose signature matches the exported native function.
[UnmanagedFunctionPointer(CallingConvention.Cdecl)]
public delegate int NativeExample(int value);

// Use the native library name recognized by NML and the exact exported symbol name.
NativeExample function = NativeLibraryManager.GetNativeFunction<NativeExample>(
    "<library-name>",
    "ExampleFunction"
);

int result = function(42);
```

The generic type `T` must be a delegate compatible with the native function's signature and calling convention. `Name` identifies the native library, and `Symbol` identifies the exported function to retrieve. Use the library name in the form expected by NML.

API:

```csharp
NativeLibraryManager.GetNativeFunction<T>(string Name, string Symbol)
    where T : Delegate
```

## Load failures and missing functions

- If a native library fails to load, the mod fails to load.
- If `GetNativeFunction<T>` cannot find the requested library or exported function, it throws an exception.

Make sure that the library exists in the correct platform folder, uses a supported file format, has the expected name, and exports the requested symbol.
