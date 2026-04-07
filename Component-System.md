# Components

Rysy uses a Component system, which is simillar to DI (Dependency Injection) Containers.

Any class can become a Component when added to a `IComponentRegistry`.

A `IComponentRegistry` allows for efficient retrieval of all components of a given type, or implementing a given interface via `GetAll<T>()`.

A `ComponentRegistryScope` can be created, which wraps over an existing `IComponentRegistry`, and all components added via the scope will be removed from the parent registry when the scope gets disposed.

- `RysyState.GlobalComponents` is the main registry, which is the parent to all other registries. Components added here will live forever.
- `Scene.Components` is a scope which will get disposed whenever the Scene changes.
- `ModModule.ComponentRegistry` is a scope which gets disposed whenever your mod gets unloaded (Like for hot-reloading).

Importantly, regardless of which scope you add your component to, it will be visible to *all* scopes, the scope just manages lifetime.

`ModModule` instances get added as Components.

## Signals

All Components can participate in the Signal System, either by listening to specific signals or emitting signals for other components to listen for.

Signals are simply classes/structs implementing the `ISignal` marker interface.

All of Rysy's builtin signals are available in the `Rysy.Signals` namespace.

### ISignalListener

The `ISignalListener<T>` allows a Component to listen for signals of type `T`. A Component may implement this interface several times for many different `T`'s.

```cs
public sealed class InteropModModule : ModModule, ISignalListener<SceneChanged>
{
    public void OnSignal(SceneChanged signal) {
        if (signal.NewScene is EditorScene editorScene) {
            Logger.Info("Switched to the EditorScene!");
        }
    }
}
```

### ISignalEmitter
The `ISignalEmitter` allows a Component to emit signals.

```cs
public record struct MyCoolSignal(int Value) : ISignal;

public sealed class MyComponent : ISignalEmitter
{
    // Gets automatically populated by the IComponentRegistry when the component is added to it.
    SignalTarget ISignalEmitter.SignalTarget { get; set; }

    public void Example() {
        // The Emit extension method emits the signal.
        this.Emit(new MyCoolSignal(1));
    }
}
```