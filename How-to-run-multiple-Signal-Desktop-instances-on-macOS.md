**The guide below is for registering multiple Signal desktop accounts when you have already registered a Signal account to a physical phone.**

* If you want to register multiple Signal accounts **NOT attached to a physical phone**, use [signal-voip-registration-helper](https://github.com/blanchardjeremy/signal-voip-registration-helper).
* If you need to register multiple Signal desktop instances on **Windows or Linux**, check out [this guide](https://blog.gnu-designs.com/howto-run-multiple-copies-of-signal-messenger-on-your-desktop-laptop/).


## How to run multiple Signal Desktop instances on macOS

1. Open the **Script Editor** app (inside Applications > Utilities)
2. Paste this code into the editor:

    ```applescript
    do shell script "'/Applications/Signal.app/Contents/MacOS/Signal' --user-data-dir=\"$HOME/.config/Signal-2\" &> /dev/null &"
    ```

    _Note: You can change `Signal-2` to be any label you want if you need to run more than two instances._


3. Go to **File > Save**
4. Give the application a name (like "**Signal Launcher 2.app**")
5. Choose where you want to save it (like your Applications folder)
6. Click the dropdown that says "**Script**" and switch it to "**Application**"

    <img width="599" height="517" alt="image" src="https://github.com/user-attachments/assets/45de51dc-1b4f-491d-9b6d-c4203ebe3788" />

7. Press **Save**
8. Launch the new app you just created. 

Proceed with the steps to [link your new Signal Desktop instance with the account on your phone](https://support.signal.org/hc/en-us/articles/360007320551-Linked-Devices).