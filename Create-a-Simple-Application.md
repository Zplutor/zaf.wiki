In this article, we are going to create a simple aplication using zaf, demonstrating the basic usage of zaf. The application is a dummy login application, like the picture shows below:

![](Create-a-Simple-Application_0.png)

Complete codes of this application locate in `example\login` directory, you can build and run the project directly.

# Initialize application

First, we need to initialize zaf and make it run. Obviously, these works should be done at the entry point `WinMain` function, as the code shows below:

```cpp
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow) {

    zaf::Application& application = zaf::Application::Instance();

    //Initialize the application.
    zaf::InitializeParameters initialize_parameters;
    application.Initialize(initialize_parameters);

    //Register begin run event, do something when the event triggers.
    application.Subscriptions() += application.BeginRunEvent().Subscribe(OnBeginRun);

    //Run application.
    application.Run();
    return 0;
}
```

We obtain the singleton instance of `zaf::Application` from `zaf::Application::Instance()`, and then call its `Initialize()` method to initialize. Note that we pass a `zaf::InitializeParameters` object as an argument, it is used to set some information into application during initialization, but we don't need it in this example, so we just leave it unmodified.

After initialization, we subscribe `BeginRunEvent()` of application with an event handler function `OnBeginRun()`, this event is triggered when application begins to run. As a corresponding event, `EndRunEvent()` is triggered when application ends running. We should do some initialization (such as create and show main window) on begin run event and do some cleanup on end run event.

Note that we must add the return value of `Subscribe()` into `application.Subscriptions()` with `+=` to keep it valid, otherwise the subscription would be cancelled.

Finally, we call `Run()` method to make application run. This method would not return until `zaf::Application::Terminate()` method is called or the main window is closed. When it returns, the application is ended as well.

# Create Main Window

Here is the implementation of `OnBeginRun()`, we create and show the main window in this function.

```cpp
static void OnBeginRun(const zaf::ApplicationBeginRunInfo&) {

    //Create a window.
    std::shared_ptr<zaf::Window> main_window = CreateMainWindow();

    //Set this window as the main window of application.
    zaf::Application::Instance().SetMainWindow(main_window);

    //Show the window.
    main_window->Show();
}
```

The implementation is very simple, there is no need to have more discussion. Note that a window is a truly main window only when it is set by `SetMainWindow()` method. As said above, when this window is closed, application ends running and exits.

Next is the implementation of `CreateMainWindow()`:

```cpp
static std::shared_ptr<zaf::Window> CreateMainWindow() {

    //Create a window and set its properties.
    std::shared_ptr<zaf::Window> main_window = zaf::Create<zaf::Window>();
    main_window->SetTitle(L"Login");
    main_window->SetSize(zaf::Size(300, 200));

    //Create controls and add them to the root control of window.
    std::vector<std::shared_ptr<zaf::Control>> controls = CreateControls();

    for (const auto& each_control : controls) {
        main_window->RootControl()->AddChild(each_control);
    }

    return main_window;
}
```

As you can see, the window is created with `zaf::Create()` function. In zaf, all windows and controls must be created with this function. This is a mandatory constraint, if you don't do that, the window or control wouldn't initialize properly and would behave abnormally. 

Every window has a default root control, which can be obtained with `RootControl()` method. Child controls are displayed in the window after they are added to the root control with `AddChild()` method.

# Create Controls

The way to create control is the same as to create window, just like below:

```cpp
static std::vector<std::shared_ptr<zaf::Control>> CreateControls() {

    //Account label.
    auto account_label = zaf::Create<zaf::Label>();
    account_label->SetText(L"Account: ");
    account_label->SetRect(zaf::Rect(30, 30, 80, 20));

    //Account text box.
    auto account_text_box = zaf::Create<zaf::TextBox>();
    account_text_box->SetRect(zaf::Rect(110, 30, 140, 20));

    //Password label.
    auto password_label = zaf::Create<zaf::Label>();
    password_label->SetText(L"Password: ");
    password_label->SetRect(zaf::Rect(30, 60, 80, 20));

    //Password text box.
    auto password_text_box = zaf::Create<zaf::TextBox>();
    password_text_box->SetUsePasswordCharacter(true);
    password_text_box->SetPasswordCharacter(L'*');
    password_text_box->SetRect(zaf::Rect(110, 60, 140, 20));

    //Sign in result label.
    auto sign_in_result_label = zaf::Create<zaf::Label>();
    sign_in_result_label->SetRect(zaf::Rect(40, 115, 80, 30));

    //Sign in button.
    auto sign_in_button = zaf::Create<zaf::Button>();
    sign_in_button->SetText(L"Sign in");
    sign_in_button->SetRect(zaf::Rect(110, 110, 80, 30));
    sign_in_button->Subscriptions() += sign_in_button->ClickEvent().Subscribe(std::bind(
        OnSignInClick, 
        account_text_box, 
        password_text_box, 
        sign_in_result_label));

    //Return controls.
    return {
        account_label,
        account_text_box,
        password_label,
        password_text_box,
        sign_in_result_label,
        sign_in_button,
    };
}
```

Is is necessary to point out again that all windows and controls in zaf must be created with `zaf::Create()` method.

In this example, all controls use manual layout. We set position and size to each control with `SetRect()` method.

# Handle Button Click Event

The last thing needed to do is to handle the button click event. We can see that in the code shows above, `zaf::Button` has `ClickEvent()` and we subscribe to it with `OnSignInClick()` function. We can also see that the return value is added to `sign_in_button->Subscriptions()` to keep it valid.

Here is the implementation of `OnSignInClick()`:

```cpp
static void OnSignInClick(
    const std::shared_ptr<zaf::TextBox>& account_text_box,
    const std::shared_ptr<zaf::TextBox>& password_text_box,
    const std::shared_ptr<zaf::Label>& sign_in_result_label) {

    if (account_text_box->Text() == L"zplutor" &&
        password_text_box->Text() == L"123456") {

        sign_in_result_label->SetTextColor(zaf::Color::Green());
        sign_in_result_label->SetText(L"OK");
    }
    else {

        sign_in_result_label->SetTextColor(zaf::Color::Red());
        sign_in_result_label->SetText(L"Wrong");
    }
}
```

The code checks the content in account and password text boxes first, and then sets color and text to the result label.