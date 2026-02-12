This page outlines how to file a bug on the Python Environments extension.

## Choose your own 🐜 adventure!

- **VS Code on the desktop?**
  - Does the Python Environments extension at least load?
    - [Yes](#the-extension-loads)
    - [No](#the-extension-wont-even-start)

---

## Desktop

### The extension loads

1. Run the `Help: Report Issue...` command from the [command palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette) 
2. select "A VS Code Extension" as the source then "Python Environments" as the extension
2. Fill in the details of the bug.
3. Click the green `Create on GitHub` button.
4. Attach any screenshots or GIFs to help explain the bug you are experiencing.
5. Submit the issue on GitHub.

#### Gathering Detailed Logs

1. Run `Developer: Set Log Level...` from the Command Palette.
2. Select `Trace`.
3. Run `Developer: Reload Window`.
4. Reproduce the problem.
5. Open the Output panel (`View` → `Output`) and select `Python Environments` in the dropdown.
6. Copy the output and attach it to the issue.

> **Tip:** Logs can contain file paths or environment details. Please review/redact secrets before sharing.

After collecting logs, you can set the log level back to `Info` (or your preferred level).

#### Performance issue

Please attach a [CPU profile of your running extensions](https://github.com/Microsoft/vscode/wiki/Performance-Issues#profile-the-running-extensions) to the issue after you create it.

---

## Related Resources

- [GitHub Issues](https://github.com/microsoft/vscode-python-environments/issues)
- [Documentation](https://github.com/microsoft/vscode-python-environments#readme)
- [VS Code Python Extension](https://github.com/microsoft/vscode-python) (for core Python language support issues)
- [Python Debugger Extension](https://github.com/microsoft/vscode-python-debugger) (for debugging issues)
