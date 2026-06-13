# Don't Stop

Don't Stop is a tiny macOS menu bar app that keeps the Mac awake using native `IOPMAssertion` power-management assertions.

## Build and Run

```sh
make build
open "build/Don't Stop.app"
```

The menu bar item is a compact laptop icon with one status word: `Off`, `Awake`, or `Lid`. Its tooltip and menu show whether the app is keeping the Mac awake.

The menu bar control panel shows a compact frosted settings window:

- Stay awake while open: prevents normal idle sleep while the MacBook is open
- Screen: let the display turn off, or keep it on
- Stop after: choose when awake mode turns off
- Run after lid closes: installs one scoped permission rule on first use, then toggles `pmset disablesleep` without repeated prompts

Left-click the menu bar item to open the compact control panel. Right-click or Command-click it to open the settings menu.

## Shortcuts

macOS does not let a regular menu bar app add its own third-party tile directly into Control Center. The closest supported path is a Shortcuts action that opens one of Don't Stop's URL commands:

```text
dont-stop://toggle
dont-stop://on
dont-stop://off
dont-stop://settings
dont-stop://lid-toggle
dont-stop://lid-on
dont-stop://lid-off
dont-stop://display-toggle
dont-stop://display-on
dont-stop://display-off
```

In Shortcuts, create a shortcut with an `Open URLs` action and paste one of those URLs. Use a laptop icon and a short name like `Awake` or `Lid`.

## Look-Away Reminder

When enabled, Don't Stop shows a full-screen blurred overlay every 25 minutes that says `Look away` and counts down from 30 seconds. Use the menu item `Start Look-Away Break Now` to trigger it manually.

## Lid Close Behavior

Don't Stop uses an IOPM assertion for normal idle sleep while the MacBook is open. For lid-closed running, the menu and settings window include `Run after lid closes`, which asks for admin permission once and runs:

```sh
sudo pmset -a disablesleep 1
```

Turning the toggle off runs:

```sh
sudo pmset -a disablesleep 0
```

This is a global macOS power setting, not an app-local assertion. Keep the Mac on a hard surface with airflow, preferably on power, and turn the setting off when the long-running job is done.

On first use, Don't Stop installs a scoped sudoers rule so future lid-mode switches do not ask for a password:

```text
<your-user> ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 1, /usr/bin/pmset -a disablesleep 0
```

## Terminal Helper

The helper writes a command file to `~/Library/Application Support/DontStop/commands` and starts the app if needed.

```sh
./bin/dont-stop on --minutes 180 --reason codex
./bin/dont-stop off
./bin/dont-stop status
./bin/dont-stop lid status
```

For Codex or Claude sessions, wrap the command so Don't Stop turns on for the process and turns off when it exits:

```sh
./bin/dont-stop run -- codex
./bin/dont-stop run -- claude
```

To also keep the Mac running with the lid closed for the lifetime of a terminal session:

```sh
./bin/dont-stop run --lid -- codex
./bin/dont-stop run --lid -- claude
```

You can manage lid-closed running directly from Terminal:

```sh
./bin/dont-stop lid on
./bin/dont-stop lid off
```

To keep the display awake too:

```sh
./bin/dont-stop on --reason demo --display
./bin/dont-stop run --display -- claude
```

## Optional Install

```sh
make install
make install-helper
```

`make install` copies the app to `~/Applications/Don't Stop.app`. `make install-helper` copies the terminal helper to `~/.local/bin/dont-stop`.

If the helper lives somewhere else, point it at the app:

```sh
DONT_STOP_APP="$HOME/Applications/Don't Stop.app" dont-stop on --reason codex
```

The app releases all assertions when you turn the mode off or quit the menu bar app.
