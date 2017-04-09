Most objects in zaf, such as windows and controls, are used as smart pointers - `std::shared_ptr`. Object needs immediate initialization after creation, and it is done in the constructor. However, there are several restrictions in constructor:

* Can not call `shared_from_this` method.
* Can not call virtual methods.

In some cases we indeed need to call these methods. So, in order to deal with the problem, zaf makes a convention - initialization should be done in a method called `Initialize` instead of the constructor.

For example, the base class of window `zaf::Window`, and the base class of control `zaf::Control`, they both have an `Initialize` method, all windows and controls needs to call this method immediately to initialize themselves after they have been created, as shown below:
```cpp
//Create and initialize a button.
std::shared_ptr<zaf::Button> button = std::make_shared<zaf::Button>();
button->Initialize();
```

zaf provides the `zaf::Create` function to simplify the object creation and initialization. This is a template function like below:
```cpp
template<typename ObjectType, typename... ArgumentTypes>
std::shared_ptr<ObjectType> Create(ArgumentTypes&&... arguments);
```

If `ObjectType` is a derived class of `zaf::Window` or `zaf::Control`, this method is actually a wrapper to call `std::make_shared` and `Initialize`, as shown below:
```cpp
template<typename ObjectType, typename... ArgumentTypes>
std::shared_ptr<ObjectType> Create(ArgumentTypes&&... arguments) {

    auto object = std::make_shared<ObjectType>(std::forward(argumens)...);
    object->Initialize();
    return object;
}
```

And if `ObjectType` is other types, this method calls `std::make_shared` directly.
```cpp
template<typename ObjectType, typename... ArgumentTypes>
std::shared_ptr<ObjectType> Create(ArgumentTypes&&... arguments) {
    
    return std::make_shared<ObjectType>(std::forward(argumens)...);
}
```

To avoid unnecessary troubles, `zaf::Create` must be used to create windows and controls in zaf.