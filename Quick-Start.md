This is a quick start tutorial for zaf. By reading this tutorial, you can learn the basic usage of zaf. In the following content, we will create a simple login window, just like the picture shows:

![](https://github.com/Zplutor/zaf/wiki/Quick-Start.png)

Complete code is at the end of this tutorial.

## Initialize Application
Firstly, we need to initialize the application and make it runs. Obviously, these works should be done at the entry point - `WinMain` function, as the code shows below:
```cpp
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow) {

    zaf::Application& application = zaf::GetApplication();

    std::error_code error_code;
    application.Initialize(error_code);

    if (! zaf::IsSucceeded(error_code)) {
        return error_code.value();
    }

    application.Run();
    return 0;
}
```
We obtain the singleton instance of `zaf::Application` from `zaf::GetApplication` function, and then call its `Initialize` method to initialize. In zaf, error information is represented by `std::error_code`, and is returned by an ouptut parameter.  It is recommended to use `zaf::IsSucceeded` function to determine whether the `std::error_code` object represents success, because it may contain a `HRESULT` value. 

After successful initialization, we call `Run` method to make the application runs. This method would not return until `zaf::Application::Terminate` method is called or the main window is closed. When it returns, the application is ended as well.

## Create Main Window
We have not create any window yet, so there is nothing when we launch the code above. Next, let's create a main window. An ideal opportunity to create main window is at the time when BeginRun event of `zaf::Application` is triggered. This happens
 after `Run` method is called, so some initialization can be done at this time. As a corresponding event, EndRun is triggered before `Run` method returns, so some cleanup can be done at this time too.

The code below shows how to listen the BeginRun event:
```cpp
application.GetBeginRunEvent().AddListener([](zaf::Application& application) {
        
    std::shared_ptr<zaf::Window> main_window = zaf::Create<zaf::Dialog>();
    main_window->SetTitle(L"Login");
    main_window->SetSize(zaf::Size(300, 200));

    application.SetMainWindow(main_window);
    main_window->Show();
});
```
All events in zaf can be listened by the same way. Here, we use a lambda expression as the callback. A dialog window is created and shown in the callback.

As you can see, any window and control in zaf must be created with `zaf::Create` function. This is a mandatory constraint, if you don't do that, the window or control would behave abnormally. Another point should be focused is `SetMainWindow` method, a window becomes the truely main window when it is passed to this method. When the main window is closed, the application terminates as well.

## Add Controls
The following step is adding various controls to main window. In zaf, every window has a root control, all children in this control can be shown in the window. The following code shows how to add children to root control:
```cpp
std::shared_ptr<zaf::Label> account_label = zaf::Create<zaf::Label>();
//Set attributes to account_label...

std::shared_ptr<zaf::TextBox> account_text_box = zaf::Create<zaf::TextBox>();
//Set attributes to account_text_box...

std::shared_ptr<zaf::Label> password_label = zaf::Create<zaf::Label>();
//Set attributes to password_label...

std::shared_ptr<zaf::TextBox> password_text_box = zaf::Create<zaf::TextBox>();
//Set attributes to password_text_box...

std::shared_ptr<zaf::Label> sign_in_result_label = zaf::Create<zaf::Label>();
//Set attributes to sign_in_result_label...

std::shared_ptr<zaf::Button> sign_in_button = zaf::Create<zaf::Button>();
//Set attributes to sign_in_button...

std::shared_ptr<zaf::Control> root_control = main_window->GetRootControl();
root_control->AddChild(account_label);
root_control->AddChild(account_text_box);
root_control->AddChild(password_label);
root_control->AddChild(password_text_box);
root_control->AddChild(sign_in_result_label);
root_control->AddChild(sign_in_button);
```
The root control can be obtained from `GetRootControl` method of a window, and then `AddChild` method can add child to the control.

## Handle Button Click
Finally, we need to handle the button's click event. Similarly, we need to listen the Click event, as the code shows below:
```cpp
sign_in_button->GetClickEvent().AddListener([account_text_box, password_text_box, sign_in_result_label](const std::shared_ptr<zaf::ClickableControl>&) {

    if (account_text_box->GetText() == L"zplutor" && password_text_box->GetText() == L"123456") {
        sign_in_result_label->SetTextColor(zaf::Color::Green);
        sign_in_result_label->SetText(L"OK");
    }
    else {
        sign_in_result_label->SetTextColor(zaf::Color::Red);
        sign_in_result_label->SetText(L"Wrong");
    }
});  
```

## Complete Code
The quick start tutorial for zaf is end here. Following is the complete code.
```cpp
#include <Windows.h>
#include <zaf/application.h>
#include <zaf/base/error.h>
#include <zaf/control/button.h>
#include <zaf/control/label.h>
#include <zaf/control/text_box.h>
#include <zaf/creation.h>
#include <zaf/window/dialog.h>

int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow) {

    zaf::Application& application = zaf::GetApplication();

    std::error_code error_code;
    application.Initialize(error_code);

    if (! zaf::IsSucceeded(error_code)) {
        return error_code.value();
    }

    application.GetBeginRunEvent().AddListener([](zaf::Application& application) {
        
        std::shared_ptr<zaf::Window> main_window = zaf::Create<zaf::Dialog>();
        main_window->SetTitle(L"Login");
        main_window->SetSize(zaf::Size(300, 200));

        std::shared_ptr<zaf::Label> account_label = zaf::Create<zaf::Label>();
        account_label->SetText(L"Account: ");
        account_label->SetRect(zaf::Rect(30, 30, 80, 20));

        std::shared_ptr<zaf::TextBox> account_text_box = zaf::Create<zaf::TextBox>();
        account_text_box->SetRect(zaf::Rect(110, 30, 140, 20));

        std::shared_ptr<zaf::Label> password_label = zaf::Create<zaf::Label>();
        password_label->SetText(L"Password: ");
        password_label->SetRect(zaf::Rect(30, 60, 80, 20));

        std::shared_ptr<zaf::TextBox> password_text_box = zaf::Create<zaf::TextBox>();
        password_text_box->SetUsePasswordCharacter(true);
        password_text_box->SetPasswordCharacter(L'*');
        password_text_box->SetRect(zaf::Rect(110, 60, 140, 20));

        std::shared_ptr<zaf::Label> sign_in_result_label = zaf::Create<zaf::Label>();
        sign_in_result_label->SetRect(zaf::Rect(40, 115, 80, 30));

        std::shared_ptr<zaf::Button> sign_in_button = zaf::Create<zaf::Button>();
        sign_in_button->SetText(L"Sign in");
        sign_in_button->SetRect(zaf::Rect(110, 110, 80, 30));
        sign_in_button->GetClickEvent().AddListener([account_text_box, password_text_box, sign_in_result_label](const std::shared_ptr<zaf::ClickableControl>&) {
        
            if (account_text_box->GetText() == L"zplutor" && password_text_box->GetText() == L"123456") {
                sign_in_result_label->SetTextColor(zaf::Color::Green);
                sign_in_result_label->SetText(L"OK");
            }
            else {
                sign_in_result_label->SetTextColor(zaf::Color::Red);
                sign_in_result_label->SetText(L"Wrong");
            }
        });

        std::shared_ptr<zaf::Control> root_control = main_window->GetRootControl();
        root_control->AddChild(account_label);
        root_control->AddChild(account_text_box);
        root_control->AddChild(password_label);
        root_control->AddChild(password_text_box);
        root_control->AddChild(sign_in_result_label);
        root_control->AddChild(sign_in_button);

        application.SetMainWindow(main_window);
        main_window->Show();
    });

    application.Run();

    return 0;
}
```