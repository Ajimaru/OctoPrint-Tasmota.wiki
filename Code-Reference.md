# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`5d9fb39`](https://github.com/Ajimaru/OctoPrint-Tasmota/commit/5d9fb393773dccfc308b16081a5044128c4e41ef)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_tasmota`](#octoprint_tasmota)

**JavaScript:** [`octoprint_tasmota/static/js/ko.iconpicker.js`](#octoprint_tasmotastaticjskoiconpickerjs) · [`octoprint_tasmota/static/js/settings_help.js`](#octoprint_tasmotastaticjssettings_helpjs) · [`octoprint_tasmota/static/js/tasmota.js`](#octoprint_tasmotastaticjstasmotajs)

## Python

### `octoprint_tasmota`

OctoPrint-Tasmota: control Tasmota smart plugs from OctoPrint.

Switches plugs manually, by G-code, @-commands and events, powers off when idle
or on thermal runaway, and records energy and sensor data in SQLite databases.

#### class `RedactingFormatter`

Bases: `logging.Formatter`

Formatter that masks device passwords, tracebacks included.

<details>
<summary>Methods (1)</summary>

**`format(record)`**

Format the record and mask device passwords in the result.

</details>

#### class `tasmotaPlugin`

Bases: `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.plugin.StartupPlugin`, `octoprint.plugin.ProgressPlugin`, `octoprint.plugin.ShutdownPlugin`, `octoprint.plugin.EventHandlerPlugin`

OctoPrint plugin that controls Tasmota smart plugs.

<details>
<summary>Methods (38)</summary>

**`on_startup(host, port)`**

Set up the debug log file handler and the plugin's databases.

**`on_after_startup()`**

Start status polling (if enabled) and the idle and keepalive timers.

**`on_shutdown()`**

Cancel the polling and keepalive timers without blocking.

**`get_settings_defaults()`**

Return the default plugin settings.

**`on_settings_load()`**

Return the settings, without device passwords for users who cannot edit
them.

**`on_settings_save(data)`**

Save the settings and update logging, polling and the idle timer
accordingly.

**`get_settings_version()`**

Return the current settings schema version.

**`on_settings_migrate(target, current=None)`**

Migrate the stored plug settings to the current schema version.

**Parameters**

- `target`: Settings version to migrate to.
- `current`: Stored settings version, or None if there is none.

**`get_assets()`**

Return the plugin's JavaScript and CSS assets for the running OctoPrint
version.

**`get_template_vars()`**

Expose the plugin version to the settings header.

**`is_template_autoescaped()`**

Enable autoescaping for the plugin's templates.

**`get_template_configs()`**

Register the navbar, settings, tab and sidebar templates.

**`on_print_progress(storage, path, progress)`**

Reset the idle timer while a print makes progress.

**`on_event(event, payload)`**

Switch plugs and manage the idle timer in response to OctoPrint events.

**`turn_on(plugip, plugidx)`**

Turn a plug on, optionally with a delayed backlog command, and report the
state.

**Parameters**

- `plugip`: Host of the plug.
- `plugidx`: Relay index on the plug.

**`turn_off(plugip, plugidx)`**

Turn a plug off, optionally with a delayed backlog command, and report the
state.

**Parameters**

- `plugip`: Host of the plug.
- `plugidx`: Relay index on the plug.

**`check_statuses()`**

Check the state of every configured plug, pruning the databases once a day.

**`check_status(plugip, plugidx)`**

Query a plug's power and sensor state and send it to the frontend.

**Parameters**

- `plugip`: Host of the plug.
- `plugidx`: Relay index on the plug.

**`set_dimmer(plugip, plugidx, value)`**

Set the brightness (0-100) of a dimmable plug and return its fresh status,
or None if the plug is unknown or not dimmable. 0 is sent as Power off:
"Dimmer 0" would be stored, and the next power on would stay dark.

**`checkSetOption26(plugip, username, password)`**

Return the plug's SetOption26 response (relay numbering for single relays).

**`setSetOption26(plugip, username, password)`**

Enable SetOption26 on the plug and return its response.

**`get_api_commands()`**

Return the simple API commands and their required parameters.

**`on_api_command(command, data)`**

Handle a simple API command; requires the control permission.

checkSetOption26 and setSetOption26 also require the settings
permission, because they contact the host and credentials from the request.

**`on_api_get(request)`**

Return energy data or trigger a status check; needs the view permission.

**`is_api_protected()`**

Restrict the simple API to logged-in users.

**`gcode_off(plug)`**

Turn a plug off from G-code unless it warns while the printer is printing.

**`gcode_on(plug)`**

Turn a plug on from G-code.

**`gcode_led(plugip, led_data)`**

Set the color and brightness of the LED plugs from an M150 command.

**Parameters**

- `plugip`: Host of the LED plug.
- `led_data`: Parsed LEDRed, LEDGreen, LEDBlue, LEDWhite and LEDBrightness values.

**`process_echo(comm, line, *args, **kwargs)`**

Received-line hook: turn a TASMOTA_M150 echo into an LED command.

**Returns:** The unchanged line.

**`processGCODE(comm_instance, phase, cmd, cmd_type, gcode, *args, **kwargs)`**

Queuing hook: handle M80/M81 plug commands and M150 LED commands.

**`processAtCommand(comm_instance, phase, command, parameters, tags=None, *args, **kwargs)`**

@-command hook: handle the TASMOTA* commands for idle power off and plugs.

**`check_temps(parsed_temps)`**

Power off the thermal runaway plugs when a bed or tool temperature is too high.

**Parameters**

- `parsed_temps`: Temperatures as parsed by OctoPrint, keyed by heater.

**`monitor_temperatures(comm, parsed_temps)`**

Temperature hook: check for thermal runaway in a separate thread.

**Returns:** The unchanged parsed_temps.

**`lookup(dic, key, *keys)`**

Return the value at a nested key path in dicts, or None.

**`plug_search(list, key1, value1, key2, value2)`**

Return the first plug whose two given keys match the values, or None.

**`deep_get(d, keys, default=None)`**

**Example**

```text
d = {'meta': {'status': 'OK', 'status_code': 200}}
deep_get(d, ['meta', 'status_code'])              # => 200
deep_get(d, ['garbage', 'status_code'])    # => None
deep_get(d, ['meta', 'garbage'], default='-') # => '-'
```

**`get_additional_permissions(*args, **kwargs)`**

Register the plugin's control and view permissions.

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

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

### `octoprint_tasmota/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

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

**`onToggleAutomaticShutdown()`**

Toggle power off on idle from the sidebar button.

**`abortShutdown()`**

Close the power-off countdown and ask the server to cancel it.

**`onBeforeBinding()`**

OctoPrint callback: load the device list from the settings.

**`onAllBound()`**

OctoPrint callback: check the state of every device.

**`onEventSettingsUpdated()`**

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
