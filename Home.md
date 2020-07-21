# Jint customization samples


## Custom javascript buildin types for Jint v3

This sample shows how to add a custom javascript type for `Guid` / `Uuid`.
That allows to call functions / indexers which use a `Guid` in dotnet.

First you need to create three classes [`UuidInstance`](https://github.com/sebastienros/jint/blob/11b0173d6ad78226bf22f56d615b94eb64b9deb0/Jint.Tests/Runtime/Domain/UuidInstance.cs#L6), [`UuidPrototype`](https://github.com/sebastienros/jint/blob/11b0173d6ad78226bf22f56d615b94eb64b9deb0/Jint.Tests/Runtime/Domain/UuidPrototype.cs#L7) and [`UuidConstructor`](https://github.com/sebastienros/jint/blob/11b0173d6ad78226bf22f56d615b94eb64b9deb0/Jint.Tests/Runtime/Domain/UuidConstructor.cs#L15).
Use the links for sample implementation.

Second step is to [register](https://github.com/sebastienros/jint/blob/11b0173d6ad78226bf22f56d615b94eb64b9deb0/Jint.Tests/Runtime/UuidTests.cs#L16) the constructor to be usable.

If you need to pass a `Guid` to the engine which should be automatically converted to your javascript type you need to thwo classes [`JsUuid`](https://github.com/sebastienros/jint/blob/11b0173d6ad78226bf22f56d615b94eb64b9deb0/Jint.Tests/Runtime/Domain/JsUuid.cs#L6) and [`UuiConverter`](https://github.com/sebastienros/jint/blob/11b0173d6ad78226bf22f56d615b94eb64b9deb0/Jint.Tests/Runtime/Domain/UuidConverter.cs#L7).
After this the converter can be [registered](https://github.com/sebastienros/jint/blob/11b0173d6ad78226bf22f56d615b94eb64b9deb0/Jint.Tests/Runtime/UuidTests.cs#L13) to the engine.

See [`UuidTests.cs`](https://github.com/sebastienros/jint/blob/11b0173d6ad78226bf22f56d615b94eb64b9deb0/Jint.Tests/Runtime/UuidTests.cs) for sample usage.