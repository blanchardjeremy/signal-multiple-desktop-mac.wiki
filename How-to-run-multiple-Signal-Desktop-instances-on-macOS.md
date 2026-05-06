**The guide below is for registering multiple Signal desktop accounts when you have already registered a Signal account to a physical phone.**

* If you want to register multiple Signal accounts **NOT attached to a physical phone**, use [signal-voip-registration-helper](https://github.com/blanchardjeremy/signal-voip-registration-helper).
* If you need to register multiple Signal desktop instances on **Windows or Linux**, check out [this guide](https://blog.gnu-designs.com/howto-run-multiple-copies-of-signal-messenger-on-your-desktop-laptop/).


## How to run multiple Signal Desktop instances on macOS

1. Open the **Script Editor** app (inside Applications > Utilities)
2. Select "New Document" from the dialog that opens
3. Paste this code into the editor:

    ```applescript
    do shell script "open -na '/Applications/Signal.app' --args --user-data-dir=\"$HOME/.config/Signal-2\""
    ```

    _Note: You can change `Signal-2` to be any label you want if you need to run more than two instances._


4. Go to **File > Save**
    1. Give the application a name (like "**Signal Launcher 2.app**")
    2. Choose where you want to save it like your main Applications folder. (By default, it will be in your user folder, which may be harder to remember.)
    3.  Click the "**File Format**" dropdown and select "**Application**" (By default, "Script" will be selected, but we don't want that option)
    4. Press **Save**

        <img width="599" height="517" alt="image" src="https://github.com/user-attachments/assets/45de51dc-1b4f-491d-9b6d-c4203ebe3788" />

5. **Drag the launch app to the Dock** (optional): (Navigate to the folder you saved it in and double-click it.)
5. **Open the new app** you just created. 
6. **Link the device:** Proceed with the usual steps to [link your new Signal Desktop instance with the account on your phone](https://support.signal.org/hc/en-us/articles/360007320551-Linked-Devices).
7. **Keep the app to the dock (optional):** If you want to keep this copy of Signal in the dock, do this: right-click on the icon in the dock > Options > select "**Keep in dock**"