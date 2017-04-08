# Create a Simple Program

This article will create a simple program, to demonstrate the basic usage of zaf. The program is a dummy login program, like the picture shows below:

![](../resource/create-a-simple-program_0.png)

The complete code of this program is located in `example\login` directory, you can build and run the project directly.

## Initialize zaf
Firstly, we need to initialize zaf and make it runs. Obviously, these works should be done at the entry point - `WinMain` function, as the code shows below:
```cpp
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow) {

    zaf::Application& application = zaf::GetApplication();

    //Initialize the application.
    std::error_code error_code;
    application.Initialize(error_code);

    //Exit if the initialization is failed.
    if (! zaf::IsSucceeded(error_code)) {
        return error_code.value();
    }

    //Register the begin run event, do something when the event triggers.
    application.GetBeginRunEvent().AddListener(OnBeginRun);

    //Begin to run.
    application.Run();
    return 0;
}
```

We obtain the singleton instance of `zaf::Application` from `zaf::GetApplication` function, and then call its `Initialize` method to initialize. And then check if the initialization succeeds, if not then exit the program.

In zaf, error information is represented by `std::error_code`, and is returned by an output parameter. It is recommended to use `zaf::IsSucceeded` function to determine whether the `std::error_code` object represents success, because it may contain a `HRESULT` value.

After successful initialization, we register the BeginRun event of `zaf::Application`. This event is triggered when zaf begins to run.  As a corresponding event, EndRun is triggered when zaf ends running. We should do some initialization (such as create and show the main window) on BeginRun, and do dome cleanup on EndRun.

Finally, we call `Run` method to make zaf runs. This method would not return until `zaf::Application::Terminate` method got called or the main window is closed. When it returns, the application is ended as well.

## Create the Main Window
Here is the implementation of `OnBeginRun`, we create and show the main window in this function.
```cpp
static void OnBeginRun(zaf::Application& application) {

    //Create a main window.
    std::shared_ptr<zaf::Window> main_window = CreateMainWindow();

    //Set this window as the main window of the application.
    application.SetMainWindow(main_window);

    //Show the window.
    main_window->Show();
}
```

The implementation is very simple, no need to have more discussion. Note that a window is a truly main window only when it is set by `SetMainWindow` method. As above said, when this window is closed, zaf ends running, and the program exits too.

Next is the implementation of `CreateMainWindow`:
```cpp
static std::shared_ptr<zaf::Window> CreateMainWindow() {

    //Create a window and set its properties.
    std::shared_ptr<zaf::Window> main_window = zaf::Create<zaf::Window>();
    main_window->SetTitle(L"Login");
    main_window->SetSize(zaf::Size(300, 200));

    //Create controls and add them to the root control of window.
    std::vector<std::shared_ptr<zaf::Control>> controls = CreateControls();

    for (const auto& each_control : controls) {
        main_window->GetRootControl()->AddChild(each_control);
    }

    return main_window;
}
```

As you can see, the window is created with `zaf::Create` function. In zaf, all windows and controls must be created with this function. This is a mandatory constraint, if you don't do that, the window or control would behave abnormally. 

Another point should be focused is SetMainWindow method, a window becomes the truely main window when it is passed to this method. When the main window is closed, the application terminates as well.

Every window has a default root control, which can be obtain with `GetRootControl` method. Child controls can be displayed in the window after they are added to the root control with `AddChild` method.

## Create Controls
The way creating control is the same as  creating window, just like below:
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
    sign_in_button->GetClickEvent().AddListener(std::bind(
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

Is is necessary to point out again that all windows and controls in zaf must be created with `zaf::Create` method.

In this example, all controls use manual layout. We set the position and size of each control with `SetRect` method.

## Handle Button Click Event
The last thing needs to do is handling the button click event. We can see that in the code shows above, `zaf::Button` has a Click event and we register `OnSignInClick` function to this event. We can also see that the 
way registering event in zaf is consistent.

Here is the implementation of `OnSignInClick`:
```cpp
static void OnSignInClick(
    const std::shared_ptr<zaf::TextBox>& account_text_box,
    const std::shared_ptr<zaf::TextBox>& password_text_box,
    const std::shared_ptr<zaf::Label>& sign_in_result_label) {

    if (account_text_box->GetText() == L"zplutor" &&
        password_text_box->GetText() == L"123456") {

        sign_in_result_label->SetDefaultTextColor(zaf::Color::Green);
        sign_in_result_label->SetText(L"OK");
    }
    else {

        sign_in_result_label->SetDefaultTextColor(zaf::Color::Red);
        sign_in_result_label->SetText(L"Wrong");
    }
}
```

The code checks the content in account and password text box first, and then sets color and text to the label.