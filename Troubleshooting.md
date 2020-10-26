## Table of Contents
- [Using a non-touchscreen device](#using-a-non-touchscreen-device)
- [Troubleshooting](#troubleshooting)
    - [Step 1: Reload](#step-1-reload)
    - [Step 2: Force reload](#step-2-force-reload)
    - [Step 3: Restart the application](#step-3-restart-the-application)
    - [Step 4: Restart the device](#step-4-restart-the-device)
    - [Step 5: Clear local data](#step-5-clear-local-data)
    - [Step 6: Re-install the application](#step-6-re-install-the-application)
- [Advanced Troubleshooting](#advanced-troubleshooting)

<br>

## Using a non-touchscreen device

The client application is designed for use mainly with the touchscreen display hardware in the exhibit, and as such the cursor is hidden by default. In the event that you need to use a mouse with the application, the cursor can be toggled on and off with the key command <kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>M</kbd>.

<br>

## Troubleshooting

In general, should any issues arise in the client application, there are a series of fixes that can be tried to quickly resolve the issue:

1. reload
2. force reload
3. restarting the application
4. restarting the device
5. clearing the local data
6. re-install the application

### Step 1: Reload

In the event of an issue, the first and easiest fix to try is a reload, either by selecting `Reload` under the `View` menu in the app menu bar or with the <kbd>cmd</kbd>+<kbd>R</kbd> key command. This will attempt to reload the application page, just like in a web browser.

### Step 2: Force reload

If a regular reload doesn't resolve the issue, the next fix to try is a force reload, either by selecting `Force Reload` under the `View` menu in the app menu bar or with the <kbd>cmd</kbd>+<kbd>shift</kbd>+<kbd>R</kbd> key command. A force reload is identical to a regular reload except that it skips any temporary caching and attempts to load all files and assets directly from source.

### Step 3: Restart the application

Should either reload method fail to fix the issue, quit and restart the application. Make sure that the application has quit completely before starting it up again.

### Step 4: Restart the device

In the event that all previous steps have failed to resolve the issue, try powering down and restarting the device running the application.

### Step 5: Clear local data

In the event that all previous steps have failed to resolve the issue, you can clear the local data from the device by selecting `Clear Local Data` under the `Debug` menu in the app menu bar.

<!-- for 0.1.6+
In the event that all previous steps have failed to resolve the issue, you can clear the local data from the device by selecting `Clear Local Data` under the `Help` menu in the app menu bar.
-->

> **NOTE:** This will completely wipe all local data and assets from the device. All location data and assets such as images & video will need to be re-downloaded from the CMS, requiring an internet connection. If the app installer DMG is still/already downloaded, it may be a better idea to try re-installing the application before trying clearing the local data.

### Step 6: Re-install the application

As a semi-last resort, you can try uninstalling and reinstalling the application. Make sure the app installer DMG is already downloaded before uninstalling, as the DMG is approx. 1.46 Gb (as of v0.1.5) and may take some time to download depending on internet connection.

<br>

## Advanced Troubleshooting

If the troubleshooting steps fail to resolve the problem, or are not possible (eg. in the case of very slow or non-existent internet access), the next option is to [submit a bug report](https://github.com/chrc-exhibit/chrc-interactive-river/issues/new?assignees=paulthewalton&labels=bug&template=bug_report.md&title=). If possible, please also include which version of the app you are running, which can be found in `About CHRC River Client` under the `CHRC River Client` menu in the app menu bar, or by finding the app in the Applications folder of the device and selecting either `Quick Look “CHRC River Client”` or `Get Info` from the <kbd>ctrl</kbd>/right-click menu.

<!-- For 0.1.6+
If the device running the application has a working internet connection, you can also just select `Report an Issue…` under the `Help` menu in the app menu bar, which will open a template bug report with the app version information already included.
-->

<br>