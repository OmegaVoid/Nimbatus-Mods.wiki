## BindableDronePart

```
public abstract class BindableDronePart : DronePart
```

### Methods

```
List<KeyBinding> GetKeyBindings()
```

Returns a List of all Input KeyBindings of the Instance

```
void AddKeyBindings(params KeyBinding[] keys)
```

Adds the given Input Keybindings to a BindableDronePart

```
void RemoveKeyBindings(params KeyBinding[] keys)
```

Removes the given Input Keybindings to a BindableDronePart

## SensorPart

```
public abstract class SensorPart : BindableDronePart
```

### Methods

```
List<EventKeyBindings> GetEventBindings()
```

Returns a List of all Output KeyBindings of the Instance

```
void AddEventBindings(params KeyBinding[] keys)
```
Adds the given Output Keybindings to a SensorPart

```
void RemoveEventBindings(params KeyBinding[] keys)
```
Removes the given Output Keybindings from a SensorPart

## IHasResources

```
public interface IHasResources
```

### Methods

```
float GetRechargePerSecond()
```



```
float GetResourceCapacity()
```



```
float GetResourceAmount()
```



```
void SetResourceAmount(float value)
```



```
void ChangeResourceHub(ResourceHub oldHub, ResourceHub newHub)
```
