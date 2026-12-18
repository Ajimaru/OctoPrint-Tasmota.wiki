# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`8a5b482`](https://github.com/Ajimaru/OctoPrint-Tasmota/commit/8a5b4822ad206d47451017aada269a748189b2db)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_tasmota`](#octoprint_tasmota)

**JavaScript:** [`octoprint_tasmota/static/js/ko.iconpicker.js`](#octoprint_tasmotastaticjskoiconpickerjs) · [`octoprint_tasmota/static/js/tasmota.js`](#octoprint_tasmotastaticjstasmotajs)

## Python

### `octoprint_tasmota`

#### class `RedactingFormatter`

Bases: `logging.Formatter`

Formatter that masks device passwords, tracebacks included.

<details>
<summary>Methods (1)</summary>

**`format(record)`**

_No docstring._

</details>

#### class `tasmotaPlugin`

Bases: `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.plugin.StartupPlugin`, `octoprint.plugin.ProgressPlugin`, `octoprint.plugin.ShutdownPlugin`, `octoprint.plugin.EventHandlerPlugin`

<details>
<summary>Methods (37)</summary>

**`on_startup(host, port)`**

_No docstring._

**`on_after_startup()`**

_No docstring._

**`on_shutdown()`**

_No docstring._

**`get_settings_defaults()`**

_No docstring._

**`on_settings_load()`**

_No docstring._

**`on_settings_save(data)`**

_No docstring._

**`get_settings_version()`**

_No docstring._

**`on_settings_migrate(target, current=None)`**

_No docstring._

**`get_assets()`**

_No docstring._

**`is_template_autoescaped()`**

_No docstring._

**`get_template_configs()`**

_No docstring._

**`on_print_progress(storage, path, progress)`**

_No docstring._

**`on_event(event, payload)`**

_No docstring._

**`turn_on(plugip, plugidx)`**

_No docstring._

**`turn_off(plugip, plugidx)`**

_No docstring._

**`check_statuses()`**

_No docstring._

**`check_status(plugip, plugidx)`**

_No docstring._

**`set_dimmer(plugip, plugidx, value)`**

Set the brightness (0-100) of a dimmable plug and return its fresh status,
or None if the plug is unknown or not dimmable. 0 is sent as Power off:
"Dimmer 0" would be stored, and the next power on would stay dark.

**`checkSetOption26(plugip, username, password)`**

_No docstring._

**`setSetOption26(plugip, username, password)`**

_No docstring._

**`get_api_commands()`**

_No docstring._

**`on_api_command(command, data)`**

_No docstring._

**`on_api_get(request)`**

_No docstring._

**`is_api_protected()`**

_No docstring._

**`gcode_off(plug)`**

_No docstring._

**`gcode_on(plug)`**

_No docstring._

**`gcode_led(plugip, led_data)`**

_No docstring._

**`process_echo(comm, line, *args, **kwargs)`**

_No docstring._

**`processGCODE(comm_instance, phase, cmd, cmd_type, gcode, *args, **kwargs)`**

_No docstring._

**`processAtCommand(comm_instance, phase, command, parameters, tags=None, *args, **kwargs)`**

_No docstring._

**`check_temps(parsed_temps)`**

_No docstring._

**`monitor_temperatures(comm, parsed_temps)`**

_No docstring._

**`lookup(dic, key, *keys)`**

_No docstring._

**`plug_search(list, key1, value1, key2, value2)`**

_No docstring._

**`deep_get(d, keys, default=None)`**

**Example**

```text
d = {'meta': {'status': 'OK', 'status_code': 200}}
deep_get(d, ['meta', 'status_code'])              # => 200
deep_get(d, ['garbage', 'status_code'])    # => None
deep_get(d, ['meta', 'garbage'], default='-') # => '-'
```

**`get_additional_permissions(*args, **kwargs)`**

_No docstring._

**`get_update_information()`**

_No docstring._

</details>

#### Functions

<details>
<summary>Functions (2)</summary>

**`redact_credentials(text)`**

Replace device passwords in a log text by one * per character.

**`query_series(db_path, table, columns, start_date, end_date)`**

Return one row per plug: "ip:idx", then comma-joined timestamps and values.

A missing reading becomes an empty entry instead of being dropped, so every
value list stays aligned with the timestamps.

</details>

## JavaScript

### `octoprint_tasmota/static/js/ko.iconpicker.js`

Knockout binding `tasmotaIconpicker` for the icon field of the device editor.
Binding and bundled library use a plugin-specific name, so another plugin's
iconpicker cannot replace them.

<details>
<summary>Members (2)</summary>

**`init(element, valueAccessor, allBindingsAccessor)`**

Set up the icon picker and write the chosen icon back to the observable.

**Parameters**

- `element` (Element): Bound input element.
- `valueAccessor` (Function): Returns the bound observable.
- `allBindingsAccessor` (Function): Other bindings, e.g. `iconpickerOptions`.

**`update(element, valueAccessor)`**

update the control when the view model changes

**Parameters**

- `element` (Element): Bound input element.
- `valueAccessor` (Function): Returns the bound observable.

</details>

### `octoprint_tasmota/static/js/tasmota.js`

View model for OctoPrint-Tasmota: navbar buttons, device editor, energy graph and
automatic power off.

Author: jneilliii
License: AGPLv3

#### `tasmotaViewModel(parameters)`

View model behind the navbar buttons, the Tasmota tab and the settings.

**Parameters**

- `parameters` (Array): Injected settings, login state, files and access view models.

<details>
<summary>Members (42)</summary>

**`gcodeOnString(data)`**

**Parameters**

- `data` (Object): Device.

**Returns (string):** The `M80` command that powers this device on.

**`gcodeOffString(data)`**

**Parameters**

- `data` (Object): Device.

**Returns (string):** The `M81` command that powers this device off.

**`get_color(data)`**

Icon colour for the device's current state.

**Parameters**

- `data` (Object): Device.

**Returns (string):** On, off or unknown colour.

**`plugStateText(plug)`**

Confirmation dialog text: the plug and its current state.

**Parameters**

- `plug` (Object): The selected plug.

**Returns (string):** The localized sentence.

**`self.filesViewModel.getAdditionalData(data)`**

Extend the file list's details with model size, filament and the estimated power cost.

**Parameters**

- `data` (Object): File entry.

**Returns (string):** HTML for the details popover.

**`onAutomaticShutdownEvent()`**

Tell the server to switch power off on idle on or off, following the toggle.

**`onToggleAutomaticShutdown(_data)`**

Toggle power off on idle from the sidebar button.

**`abortShutdown(_abortShutdownValue)`**

Close the power-off countdown and ask the server to cancel it.

**Parameters**

- `_abortShutdownValue` (any): Value passed by the countdown notice.

**`onBeforeBinding()`**

OctoPrint callback: load the device list from the settings.

**`onAllBound()`**

OctoPrint callback: check the state of every device.

**`onEventSettingsUpdated(_payload)`**

OctoPrint event: reload the settings and the device list after a save.

**`onEventPrinterStateChanged(payload)`**

OctoPrint event: remember whether a print is running, for the power-off warning.

**Parameters**

- `payload` (Object): Event payload with `state_id`.

**`getDefaultBackground()`**

**Returns (string):** The browser's default background colour.

**`getInheritedBackgroundColor(el)`**

Find the background colour an element effectively shows, so the graph matches the theme.

**Parameters**

- `el` (Element): Element to inspect.

**Returns (string):** CSS colour.

**`splitSeries(csv)`**

Split a comma-joined series from the API into plot values.

**Parameters**

- `csv` (?string): Values joined by commas; empty entries are missing readings.

**Returns (?Array):** The values with missing readings as null (a gap in the plot), or null when the whole series is missing.

**`plotEnergyData()`**

Load energy and sensor data for the selected time range and draw the Plotly graph.

**`toggle_legend()`**

Show or hide the graph legend.

**`onTabChange(current, previous)`**

OctoPrint callback: draw the graph when the Tasmota tab opens.

**Parameters**

- `current` (string): Selector of the tab now shown.
- `previous` (string): Selector of the tab shown before.

**`graphWindowMinutes()`**

Length of the selected graph range in minutes.

**Returns (number|undefined):** Minutes, or undefined for an invalid range.

**`refreshGraph()`**

Redraw the graph. A range that ends "now" moves along; a range picked
by hand in the past is left as it is.

**`graphRefreshMinutes()`**

Refresh interval of the open graph: the polling interval, as new
readings only arrive with polling.

**Returns (number):** Minutes, or 0 when polling is off.

**`startGraphRefresh()`**

Start redrawing the open graph at the polling interval.

**`stopGraphRefresh()`**

Stop redrawing the graph, e.g. when its tab is closed.

**`addPlug()`**

Open the editor with a new device using the defaults.

**`editPlug(data)`**

Open the editor for a device.

**Parameters**

- `data` (Object): Device.

**`removePlug(row)`**

Remove a device from the list; saved with the settings.

**Parameters**

- `row` (Object): Device.

**`cancelClick(data)`**

Stop showing a device as busy.

**Parameters**

- `data` (Object): Device.

**`onDataUpdaterPluginMessage(plugin, data)`**

OctoPrint callback: apply device states, power-off countdowns and other plugin messages.

**Parameters**

- `plugin` (string): Sending plugin's identifier.
- `data` (Object): Push message.

**`toggleRelay(data)`**

Switch a device from its navbar button, depending on its current state.

**Parameters**

- `data` (Object): Device.

**`turnOn(data)`**

**Parameters**

- `data` (Object): Device to power on.

**`dimmerText(data)`**

Brightness of a dimmable device for the slider label.

**Parameters**

- `data` (Object): Device.

**Returns (string):** Brightness in percent, or "-" while unknown.

**`setDimmer(data, event)`**

Send the slider's brightness to a dimmable device. Bound to "change",
so a drag sends one command when the slider is released.

**Parameters**

- `data` (Object): Device.
- `event` (Event): Change event of the range input.

**`sendTurnOn(data)`**

Send the power-on command for a device.

**Parameters**

- `data` (Object): Device.

**`turnOff(data)`**

Power a device off, asking first when its warning options say so.

**Parameters**

- `data` (Object): Device.

**`sendTurnOff(data)`**

Send the power-off command for a device.

**Parameters**

- `data` (Object): Device.

**`checkSetOption26(data, evt)`**

Editor button: read the device's `SetOption26` (relay naming in JSON replies).

**Parameters**

- `data` (Object): Device in the editor.
- `evt` (Event): Click event.

**`checkStatus(data)`**

Ask the server for a device's current state.

**Parameters**

- `data` (Object): Device.

**`checkStatuses()`**

Check the state of every configured device.

</details>
