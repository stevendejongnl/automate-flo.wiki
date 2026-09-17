# Block Reference

Every block type `automate_flo` currently supports, with its Automate UI name, numeric type ID, Java inheritance chain, and exact field layout. All 25 have a real fixture in `tests/fixtures/` that was pushed to an actual Automate 1.53.2 install via adb and confirmed accepted (see [[Testing]]).

Fields marked "OBJECT ref, null" are legal to omit — Automate accepted every fixture below with these fields absent.

## FlowBeginning — id 1072
[Official docs](https://llamalab.com/automate/doc/block/flow_beginning.html)

The flow's entry point. See [[Format Specification]] for its field layout (it's slightly different from every other block, since it's not an `Action` or `Decision`).

## AppKill — id 1221
[Official docs](https://llamalab.com/automate/doc/block/app_kill.html)

"Kill app" in the UI. Extends `Action`.

```
header, onComplete
packageName   (StringExpr)
```

## ActivityStart — id 1001
[Official docs](https://llamalab.com/automate/doc/block/activity_start.html)

"App start" in the UI. Extends `IntentAction` extends `Action`. Field order confirmed both from decompiled source (`IntentAction.r()`/`t()`) **and** by opening the real edit screen in the app — the on-screen field order (Package, Activity class, Action, Data URI, MIME type, Category, Extras, Flags) matches exactly.

```
header, onComplete
packageName, className, action, uri, mimeType, categories, extras, flags
  (all OBJECT refs; only packageName is non-null in the fixtures, as a StringExpr)
activityOptions   (OBJECT ref, null)
chooser           (OBJECT ref, null)
```

## Delay — id 1046
[Official docs](https://llamalab.com/automate/doc/block/delay.html)

Extends `IntermittentAction` extends `Action`.

```
header, onComplete
continuity   (OBJECT ref, boxed Integer, null = default)
wakeup       (OBJECT ref, null = default true)
duration     (DoubleExpr — seconds)
```

## CarModeEnabled — id 1201
[Official docs](https://llamalab.com/automate/doc/block/car_mode_enabled.html)

"Car mode enabled?" in the UI. Extends `IntermittentDecision` extends `Decision` — **no `onComplete`**, branches instead.

This is also, notably, **the mechanism Automate uses to detect Android Auto connecting** — there is no dedicated Android Auto / projection / headunit block anywhere in the app. Android Auto puts the phone into standard `UiModeManager` car mode, and this block is what reacts to that. Confirmed by searching "car"/"auto"/"usb" in the live block picker and in `strings.xml` — nothing Android-Auto-specific exists.

```
header
onPositive   (OBJECT ref — branch when car mode IS enabled)
onNegative   (OBJECT ref — branch when NOT enabled)
continuity   (OBJECT ref, boxed Integer, null = default)
```

## ToastShow — id 1120
[Official docs](https://llamalab.com/automate/doc/block/toast_show.html)

"Show toast message" in the UI. Extends `IntermittentAction` extends `Action`.

```
header, onComplete
continuity   (OBJECT ref, null = default)
message      (StringExpr)
duration     (OBJECT ref, null = default)
```

## NotificationShow — id 1103
[Official docs](https://llamalab.com/automate/doc/block/notification_show.html)

"Show notification" in the UI. Extends `IntermittentDecision` extends `Decision` — `onPositive` fires when the notification is tapped, `onNegative` when it's dismissed or times out.

```
header
onPositive, onNegative
continuity, title, message, shortCriticalText, pictureUri, personUri,
smallIconUri, largeIconUri, primaryLayoutXml, bigLayoutXml,
headsUpLayoutXml, color, cancellable, ongoing, visibility, category,
groupKey, channelId, progress, when
varKey            (VariableExpr or null)
varInterfaceUri   (VariableExpr or null)
```

Source has many `if version >= N` gates for older-format backward compatibility; all of them resolve to "always write" at version 114, so the field list above is exhaustive for files this library produces.

## SmsSend — id 1122
[Official docs](https://llamalab.com/automate/doc/block/sms_send.html)

"Send SMS" in the UI. Extends `IntermittentAction` extends `Action`.

```
header, onComplete
continuity, phoneNumber, subscriptionId, message, multipartLimit, hidden
varMultipartCount   (VariableExpr or null)
```

## VariableAssign — id 1012
[Official docs](https://llamalab.com/automate/doc/block/variable_assign.html)

"Assign variable" in the UI. Extends `Action`.

```
header, onComplete
value      (expression)
variable   (VariableExpr — required at runtime; Automate throws
            RequiredVariableMissingException if null when the flow *runs*,
            though the file still imports fine without it)
```

## WifiNetworkConnected — id 1146
[Official docs](https://llamalab.com/automate/doc/block/wifi_network_connected.html)

"Wifi network connected?" in the UI. Extends `IntermittentDecision` extends `Decision`.

```
header
onPositive, onNegative
continuity, ssid, bssid
varConnectedSsid, varConnectedBssid, varConnectedCapabilities,
varConnectedLinkSpeed, varConnectedFrequency, varConnectedIpAddress
  (all var* fields VariableExpr or null)
```

## BluetoothDeviceConnected — id 1153
[Official docs](https://llamalab.com/automate/doc/block/bluetooth_device_connected.html)

"Bluetooth device connected?" in the UI. Extends `IntermittentDecision` extends `Decision`.

```
header
onPositive, onNegative
continuity, deviceAddress, deviceName, deviceClass, pairedOnly
varConnectedDeviceAddress, varConnectedDeviceName, varConnectedDeviceClass
```

Leaving `deviceAddress`/`deviceName` both null matches "any device" in the UI — no device-picker interaction was needed to build a valid flow.

## BatteryLevel — id 1021
[Official docs](https://llamalab.com/automate/doc/block/battery_level.html)

"Battery level" in the UI. Extends `LevelDecision` extends `IntermittentDecision` extends `Decision`.

```
header
onPositive, onNegative
continuity, minLevel, maxLevel
varLevel   (VariableExpr or null)
```

## HttpRequest — id 1087
[Official docs](https://llamalab.com/automate/doc/block/http_request.html)

"HTTP request" in the UI. Extends `Action` directly (no legacy version gates below 114, so the field list is straightforward).

```
header, onComplete
networkInterface, url, method, account, timeout, alias, trust,
dontRedirect, contentType, bodyPart, bodyPath, headers, saveResponse,
responsePath
varResponseCode      (VariableExpr or null)
varResponseBody      (VariableExpr or null)
varResponseHeaders   (VariableExpr or null)
```

## ExpressionDecision — id 1058
[Official docs](https://llamalab.com/automate/doc/block/expression_decision.html)

"Expression" in the UI. Extends `Decision` **directly** — unlike every other Decision-family block above, it does NOT extend `IntermittentDecision` and has **no `continuity` field**. Confirmed both from the source's class declaration and empirically: writing a continuity object here (matching the shape of the other Decision blocks) misaligned every field after it and Automate flatly rejected the file with "Failed to read flow".

```
header
onPositive, onNegative
expression   (any expression object, e.g. StringExpr/DoubleExpr)
```

## Label — id 1288
[Official docs](https://llamalab.com/automate/doc/block/label.html)

"Label" in the UI. Extends `Action`. A connectable jump-target anchor with one extra field.

```
header, onComplete
value   (OBJECT ref, the label's name/id expression, null legal)
```

`Goto` (id 1287, the block that jumps *to* a `Label`) is **not implemented**. Its field layout is a `uvarint` count followed by that many object-refs into already-written `Label` nodes, plus a dynamic `labelValue` expression — meaningfully more involved than everything else added so far, and skipped for now. `Label` itself is still useful standalone as a no-op anchor reachable via any other block's `onComplete`.

## ClipboardSet — id 1033
[Official docs](https://llamalab.com/automate/doc/block/clipboard_set.html)

"Set clipboard" in the UI. Extends `Action`.

```
header, onComplete
text, htmlText, uri, mimeType, label, sensitive   (all OBJECT refs, null legal)
```

At least one of `text`/`htmlText`/`uri` is needed for the block to do anything at runtime, but the file imports fine with all of them absent.

## ClipboardGet — id 1032
[Official docs](https://llamalab.com/automate/doc/block/clipboard_get.html)

"Get clipboard" in the UI. Extends `IntermittentAction` extends `Action`.

```
header, onComplete
continuity
varContent   (VariableExpr or null)
```

## WifiEnabled — id 1147
[Official docs](https://llamalab.com/automate/doc/block/wifi_enabled.html)

"Wifi enabled?" in the UI. Extends `IntermittentDecision` extends `Decision` **directly** — no fields beyond the Decision base (onPositive, onNegative, continuity).

```
header
onPositive, onNegative, continuity
```

[`BluetoothEnabled`](https://llamalab.com/automate/doc/block/bluetooth_enabled.html) (id 1155) is identical in shape — same base classes, zero extra fields.

## WifiSetState — id 1149
[Official docs](https://llamalab.com/automate/doc/block/wifi_set_state.html)

"Set wifi state" in the UI. Extends `SetStateAction` extends `Action`.

```
header, onComplete
state   (OBJECT ref, boolean-valued expression)
```

[`BluetoothSetState`](https://llamalab.com/automate/doc/block/bluetooth_set_state.html) (id 1156) is identical in shape.

**Important:** `state` is typed `InterfaceC1601v0` like every other expression field and evaluated at runtime by truthiness (nonzero number or non-empty string = true) — it is **not** the raw boxed-`Boolean` wire type (id 1, `BooleanExpr` in this library's terms). A raw boxed `Boolean` does not implement `InterfaceC1601v0`, and Automate rejected a generated file that used one directly ("Failed to read flow"). Encode boolean state as `DoubleExpr(1.0)`/`DoubleExpr(0.0)` instead — this library's `WifiSetState(..., state=True/False)` constructor does this conversion for you.

## ScreenBrightness — id 1113
[Official docs](https://llamalab.com/automate/doc/block/screen_brightness.html)

"Screen brightness" in the UI. Extends `LevelDecision` extends `IntermittentDecision` extends `Decision`.

```
header
onPositive, onNegative, continuity, minLevel, maxLevel, varLevel
scale, auto, varAuto, varAdjustment
```

## ScreenBrightnessSet — id 1114
[Official docs](https://llamalab.com/automate/doc/block/screen_brightness_set.html)

"Set screen brightness" in the UI. Extends `Action`.

```
header, onComplete
level, scale, auto, adjustment
```

## DeviceKeepAwake — id 1115
[Official docs](https://llamalab.com/automate/doc/block/device_keep_awake.html)

"Keep device awake" in the UI. Extends `Action`.

```
header, onComplete
wakeState, wifiState, wakeup
```

## LogAppend — id 1093
[Official docs](https://llamalab.com/automate/doc/block/log_append.html)

"Append to log" in the UI. Extends `Action`.

```
header, onComplete
message, whenLogging
```

## AccessibilityButton — id 1334
[Official docs](https://llamalab.com/automate/doc/block/accessibility_button.html)

"Accessibility button" in the UI. Extends `Action`. `displayId` is an
`OBJECT ref` field left null in every sample -- the live edit screen shows
no additional input fields, consistent with it being a picker with no
required selection.

```
header, onComplete
displayId (OBJECT ref, null)
```

## AccountGenericAdd — id 1236
[Official docs](https://llamalab.com/automate/doc/block/account_generic_add.html)

"Account generic add" in the UI, category Content. Extends `Action`.
Confirmed via the live edit screen: exactly 3 text fields in this order
(Account name, Username, Password), all legal to leave null.

```
header, onComplete
accountName (OBJECT ref, null)
username (OBJECT ref, null)
password (OBJECT ref, null)
```

## AccountPick — id 1000
[Official docs](https://llamalab.com/automate/doc/block/account_pick.html)

"Account pick?" in the UI. Extends `ActivityDecision` extends `Decision`
directly (like `ExpressionDecision`, no continuity field). The live edit
screen only shows "Show window directly if possible" (`startActivity`)
and two output variables; `timeout`/`notificationChannelId`/`accountType`
aren't UI-visible but are always present in the wire format per source
(version gates 9 and 77 are always satisfied). Confirmed null-safe on
the real device -- this is the picker-block null-field escape hatch
described in HANDOFF.md, so unlike `Goto` this block did not need to be
skipped.

```
header, onPositive, onNegative
timeout (OBJECT ref, null)
startActivity (OBJECT ref, null)
notificationChannelId (OBJECT ref, null)
accountType (OBJECT ref, null)
varPickedAccountName (VariableExpr, null)
varPickedAccountType (VariableExpr, null)
```

## AccountSyncEnabled — id 1019
[Official docs](https://llamalab.com/automate/doc/block/account_sync_enabled.html)

"Account sync enabled?" in the UI. Extends `IntermittentDecision` directly
(onPositive/onNegative/continuity). The live edit screen shows a "Pick
account" picker widget instead of separate text fields, but all three
underlying fields (accountName/accountType/authority) are always present
in the wire format per source. Confirmed null-safe on the real device.

```
header, onPositive, onNegative, continuity
accountName (OBJECT ref, null)
accountType (OBJECT ref, null)
authority (OBJECT ref, null)
```

## AccountSyncRequest — id 1230
[Official docs](https://llamalab.com/automate/doc/block/account_sync_request.html)

"Account sync request" in the UI. Extends `Action` directly. Confirmed
null-safe on the real device.

```
header, onComplete
accountName (OBJECT ref, null)
accountType (OBJECT ref, null)
authority (OBJECT ref, null)
```

## AccountSyncSetState — id 1020
[Official docs](https://llamalab.com/automate/doc/block/account_sync_set_state.html)

"Account sync set state" in the UI. Extends `SetStateAction` extends
`Action` directly (same base class as `WifiSetState`/`BluetoothSetState`),
plus the same accountName/accountType/authority trailing fields as
`AccountSyncEnabled`/`AccountSyncRequest`. Confirmed null-safe on the real
device.

```
header, onComplete
state (OBJECT ref, boolean expression)
accountName (OBJECT ref, null)
accountType (OBJECT ref, null)
authority (OBJECT ref, null)
```

## ActivityStartVoice — id 1346
[Official docs](https://llamalab.com/automate/doc/block/activity_start_voice.html)

"App start voice" in the UI. Extends `IntentAction` directly with no
overrides of its own — exactly the same base 8 fields as `ActivityStart`
(packageName..flags), without `ActivityStart`'s own extra
activityOptions/chooser fields.

```
header, onComplete
packageName (StringExpr, required)
className, action, uri, mimeType, categories, extras, flags (OBJECT refs, null)
```

## ActivityStartResult — id 1002
[Official docs](https://llamalab.com/automate/doc/block/activity_start_result.html)

"App start for result" in the UI. Extends `ActivityIntentDecision` extends
`IntentDecision` extends `Decision`. A subtlety in the source:
`Decision.S()` calls its `u(dVar)` hook — overridden here to write
timeout/startActivity/notificationChannelId — *before*
`IntentDecision.S()` appends its own packageName..flags fields, so those
two parent classes' fields interleave in the wire format rather than
appearing as two separate contiguous blocks.

```
header, onPositive, onNegative
timeout (OBJECT ref, null)
startActivity (OBJECT ref, null)
notificationChannelId (OBJECT ref, null)
packageName (StringExpr, required)
className, action, uri, mimeType, categories, extras, flags (OBJECT refs, null)
activityOptions (OBJECT ref, null)
varResultUri (VariableExpr, null)
varResultExtras (VariableExpr, null)
```

## AdbShellCommand — id 1342
[Official docs](https://llamalab.com/automate/doc/block/adb_shell_command.html)

"ADB shell command" in the UI. Extends `AdbAction` extends `Action` — a
new base class in this batch, shared with `AdbProtocolSet`, adding
host/port/security/alias (ADB-over-network connection details) ahead of
each subclass's own fields.

```
header, onComplete
host (OBJECT ref, null)
port (OBJECT ref, null)
security (OBJECT ref, null)
alias (OBJECT ref, null)
command (OBJECT ref, null; StringExpr when a plain str is passed)
varStdout (VariableExpr, null)
varStderr (VariableExpr, null)
varExitCode (VariableExpr, null)
```

## AdbProtocolSet — id 1380
[Official docs](https://llamalab.com/automate/doc/block/adb_protocol_set.html)

"ADB protocol set" in the UI. Extends `AdbAction` extends `Action` — same
host/port/security/alias fields as `AdbShellCommand`, then its own
protocol/tcpipPort.

```
header, onComplete
host (OBJECT ref, null)
port (OBJECT ref, null)
security (OBJECT ref, null)
alias (OBJECT ref, null)
protocol (OBJECT ref, null)
tcpipPort (OBJECT ref, null)
```

## AirplaneModeEnabled — id 1003
[Official docs](https://llamalab.com/automate/doc/block/airplane_mode_enabled.html)

"Airplane mode enabled?" in the UI. Extends `IntermittentDecision` extends `Decision` **directly** — no fields beyond the Decision base (onPositive, onNegative, continuity).

```
header
onPositive, onNegative, continuity
```

Identical in shape to `WifiEnabled`/`BluetoothEnabled`.

## AirplaneModeSetState — id 1165
[Official docs](https://llamalab.com/automate/doc/block/airplane_mode_set_state.html)

"Set airplane mode state" in the UI. Extends `SetStateAction` extends `Action`.

```
header, onComplete
state   (OBJECT ref, boolean-valued expression)
```

Identical in shape to `WifiSetState`/`BluetoothSetState` -- same boolean-expression encoding caveat applies (see `WifiSetState` above).

## Alarm — id 1210
[Official docs](https://llamalab.com/automate/doc/block/alarm.html)

"Alarm" in the UI. Extends `IntermittentDecision` extends `Decision` directly, plus one extra field: `varAlarmTimestamp`, a `VariableExpr` reference (or null) the block writes the next alarm's epoch-seconds trigger time into.

```
header
onPositive, onNegative, continuity
varAlarmTimestamp (OBJECT ref, VariableExpr or null)
```

Same raw pass-through convention as `LevelDecision`'s `varLevel` -- no wrapping, caller passes a `VariableExpr` instance or `None` directly.

## AlarmAdd — id 1182
[Official docs](https://llamalab.com/automate/doc/block/alarm_add.html)

"Add alarm" in the UI. Extends `Action` directly.

```
header, onComplete
timeOfDay (OBJECT ref, numeric expression -- millis since midnight, null)
weekdays  (OBJECT ref, numeric expression -- day-of-week bitmask, null)
label     (OBJECT ref, string expression, null)
soundUri  (OBJECT ref, string expression, null)
vibrate   (OBJECT ref, boolean expression, null)
```

## AlternativeLaunch — id 1336
[Official docs](https://llamalab.com/automate/doc/block/alternative_launch.html)

"Alternative launch" in the UI. Extends `Action` directly -- one nullable `title` string-expression field.

```
header, onComplete
title (OBJECT ref, string expression, null)
```

## AmbientLight — id 1004
[Official docs](https://llamalab.com/automate/doc/block/ambient_light.html)

"Ambient light" in the UI. Extends `LevelDecision` extends `IntermittentDecision` extends `Decision` -- no extra fields beyond minLevel/maxLevel/varLevel. Identical in shape to `BatteryLevel`; the real class extends an intermediate `SensorLevelDecision` for its runtime sensor-polling behavior, but that adds no wire-serialized fields.

```
header
onPositive, onNegative, continuity
minLevel, maxLevel, varLevel
```

## AmbientTemperature — id 1005
[Official docs](https://llamalab.com/automate/doc/block/ambient_temperature.html)

"Ambient temperature" in the UI. Identical in shape to `AmbientLight`/`BatteryLevel` -- `LevelDecision`, no extra fields.

```
header
onPositive, onNegative, continuity
minLevel, maxLevel, varLevel
```

## AndroidVersion — id 1244
[Official docs](https://llamalab.com/automate/doc/block/android_version.html)

"Android version" in the UI. Extends `Decision` **directly** -- onPositive/onNegative, then its own minLevel/maxLevel/varLevel fields, but **no continuity field**. Same "Decision used directly" family as `ExpressionDecision`/`AccountPick`/`ActivityStartResult` -- despite sharing field *names* with `LevelDecision`, it is not a `LevelDecision` subclass on the wire (no continuity slot).

```
header
onPositive, onNegative
minLevel, maxLevel, varLevel
```

## AppClearCache — id 1235
[Official docs](https://llamalab.com/automate/doc/block/app_clear_cache.html)

"Clear app cache" in the UI. Extends `PackageAction` extends `Action` -- one `packageName` field. Identical in shape to `AppKill`.

```
header, onComplete
packageName (OBJECT ref, string expression -- literal wrapper via StringExpr)
```

## AppForeground — id 1006
[Official docs](https://llamalab.com/automate/doc/block/app_foreground.html)

"App foreground" in the UI. Extends `IntermittentDecision` extends `Decision` directly, plus four extra fields: `packageName`/`className` (nullable string expressions), `varForegroundPackageName`/`varForegroundClassName` (nullable `VariableExpr`, raw pass-through, no wrapping).

```
header
onPositive, onNegative, continuity
packageName (OBJECT ref, string expression, null)
className   (OBJECT ref, string expression, null)
varForegroundPackageName (OBJECT ref, VariableExpr or null)
varForegroundClassName   (OBJECT ref, VariableExpr or null)
```

## AppInstalled — id 1007
[Official docs](https://llamalab.com/automate/doc/block/app_installed.html)

"App installed?" in the UI. Extends `IntermittentDecision` directly, plus `packageName` (nullable string expression) and 8 variable-reference fields (raw `VariableExpr`, no wrapping): `varPackageName`, `varDisplayName`, `varVersionCode`, `varVersionName`, `varCacheSize`, `varDataSize`, `varCodeSize`, `varSourceDirs`. Several are version-gated in source (19/48/48/64/64/64/96) but all gates are always satisfied at this library's target version 114.

```
header
onPositive, onNegative, continuity
packageName (OBJECT ref, string expression, null)
varPackageName, varDisplayName, varVersionCode, varVersionName,
varCacheSize, varDataSize, varCodeSize, varSourceDirs (OBJECT ref, VariableExpr or null, x8)
```

## AppKillBackground — id 1008
[Official docs](https://llamalab.com/automate/doc/block/app_kill_background.html)

"Kill app background" in the UI. Extends `PackageAction` extends `Action` -- one `packageName` field. Identical in shape to `AppClearCache`/`AppKill`.

```
header, onComplete
packageName (OBJECT ref, string expression -- literal wrapper via StringExpr)
```

## AppList — id 1305
[Official docs](https://llamalab.com/automate/doc/block/app_list.html)

"List apps" in the UI. Extends `Action` directly. Four optional numeric-expression fields (`flagsInclude`, `flagsExclude`, `states`, `categories` -- bitmask/enum values, wrapped via `wrap_double`), then two variable-reference fields (`varPackageNames`, `varDisplayNames`, raw pass-through).

```
header, onComplete
flagsInclude, flagsExclude, states, categories (OBJECT ref, numeric expression or null, x4)
varPackageNames, varDisplayNames (OBJECT ref, VariableExpr or null, x2)
```

## AppNotificationsEnabled — id 1242
[Official docs](https://llamalab.com/automate/doc/block/app_notifications_enabled.html)

"App notifications enabled?" in the UI. Extends `Decision` **directly** -- onPositive/onNegative only, no continuity, plus one `packageName` string-expression field. Same "Decision used directly" family as `AndroidVersion`/`ExpressionDecision`/`AccountPick`/`ActivityStartResult`.

```
header
onPositive, onNegative
packageName (OBJECT ref, string expression, null)
```

## AppNotificationsPriorityGet — id 1306
[Official docs](https://llamalab.com/automate/doc/block/app_notifications_priority_get.html)

"Get app notifications priority" in the UI. Extends `Action` directly -- `packageName` (string expression), `varPriority` (VariableExpr, raw pass-through).

```
header, onComplete
packageName (OBJECT ref, string expression, null)
varPriority (OBJECT ref, VariableExpr or null)
```

## AppNotificationsPrioritySet — id 1307
[Official docs](https://llamalab.com/automate/doc/block/app_notifications_priority_set.html)

"Set app notifications priority" in the UI. Extends `Action` directly -- `packageName` (string expression), `priority` (numeric expression, wrapped via `wrap_double`).

```
header, onComplete
packageName (OBJECT ref, string expression, null)
priority    (OBJECT ref, numeric expression, null)
```

## AppNotificationsSetState — id 1243
[Official docs](https://llamalab.com/automate/doc/block/app_notifications_set_state.html)

"Set app notifications state" in the UI. Extends `Action` directly -- `packageName` (string expression), `state` (boolean-valued expression, wrapped via `wrap_bool` -- same pattern as `WifiSetState`).

```
header, onComplete
packageName (OBJECT ref, string expression, null)
state       (OBJECT ref, boolean-valued expression via DoubleExpr 1.0/0.0, null)
```

## AppNotificationsVisibilityGet — id 1308
[Official docs](https://llamalab.com/automate/doc/block/app_notifications_visibility_get.html)

"Get app notifications visibility" in the UI. Extends `Action` directly -- `packageName` (string expression), `varVisibility` (VariableExpr, raw pass-through). Same shape as `AppNotificationsPriorityGet`.

```
header, onComplete
packageName   (OBJECT ref, string expression, null)
varVisibility (OBJECT ref, VariableExpr or null)
```

## AppNotificationsVisibilitySet — id 1309
[Official docs](https://llamalab.com/automate/doc/block/app_notifications_visibility_set.html)

"Set app notifications visibility" in the UI. Extends `Action` directly -- `packageName` (string expression), `visibility` (numeric expression, wrapped via `wrap_double`). Same shape as `AppNotificationsPrioritySet`.

```
header, onComplete
packageName (OBJECT ref, string expression, null)
visibility  (OBJECT ref, numeric expression, null)
```

## AppOpMode — id 1250
[Official docs](https://llamalab.com/automate/doc/block/app_op_mode.html)

"App op mode" in the UI. Extends `Decision` **directly** -- onPositive/onNegative only, no continuity. Fields: `packageName` (string expression), `opstr` (string expression -- the app-op name, e.g. `"android:fine_location"`), `mode` (numeric expression, wrapped via `wrap_double`), `varCurrentMode` (VariableExpr, raw pass-through). Same "Decision used directly" family as `AndroidVersion`/`AppNotificationsEnabled`/`ExpressionDecision`/`AccountPick`/`ActivityStartResult`.

```
header
onPositive, onNegative
packageName    (OBJECT ref, string expression, null)
opstr          (OBJECT ref, string expression, null)
mode           (OBJECT ref, numeric expression, null)
varCurrentMode (OBJECT ref, VariableExpr or null)
```

## AppOpModeSet — id 1251
[Official docs](https://llamalab.com/automate/doc/block/app_op_mode_set.html)

"Set app op mode" in the UI. Extends `PackageAction` extends `Action` -- `packageName` (string expression), then `opstr` (string expression, the app-op name), `mode` (numeric expression, wrapped via `wrap_double`).

```
header, onComplete
packageName (OBJECT ref, string expression, null)
opstr       (OBJECT ref, string expression, null)
mode        (OBJECT ref, numeric expression, null)
```

## AppPick — id 1237
[Official docs](https://llamalab.com/automate/doc/block/app_pick.html)

"App pick" in the UI. Extends `ActivityDecision` extends `Decision` directly -- no continuity field. `Decision.S()` writes onPositive/onNegative, then the `ActivityDecision` trio (`timeout`/`startActivity`/`notificationChannelId`, duplicated inline per this library's convention), then `AppPick`'s own `flagsInclude`/`flagsExclude`/`states` (numeric expressions) and `varPackageName` (VariableExpr). Launches Android's real app-picker Activity at runtime, but the `.flo` encoding itself needs no special escape hatch -- every field is an ordinary optional expression.

```
header
onPositive, onNegative
timeout               (OBJECT ref, numeric expression, null)
startActivity         (OBJECT ref, numeric expression, null)
notificationChannelId (OBJECT ref, string expression, null)
flagsInclude          (OBJECT ref, numeric expression, null)
flagsExclude          (OBJECT ref, numeric expression, null)
states                (OBJECT ref, numeric expression, null)
varPackageName        (OBJECT ref, VariableExpr or null)
```

## AppUsage — id 1310
[Official docs](https://llamalab.com/automate/doc/block/app_usage.html)

"App usage" in the UI. Extends `Action` directly. Fields (all version gates satisfied at version 114): `minTimestamp`, `maxTimestamp`, `interval` (numeric expressions), `packageName` (string expression), `statistic` (numeric expression), `varUsageDuration`, `varLastUsedTimestamp`, `varStatsStartTimestamp`, `varStatsEndTimestamp` (VariableExpr, raw pass-through).

```
header, onComplete
minTimestamp           (OBJECT ref, numeric expression, null)
maxTimestamp           (OBJECT ref, numeric expression, null)
interval                (OBJECT ref, numeric expression, null)
packageName             (OBJECT ref, string expression, null)
statistic                (OBJECT ref, numeric expression, null)
varUsageDuration         (OBJECT ref, VariableExpr or null)
varLastUsedTimestamp     (OBJECT ref, VariableExpr or null)
varStatsStartTimestamp   (OBJECT ref, VariableExpr or null)
varStatsEndTimestamp     (OBJECT ref, VariableExpr or null)
```

## AppWidgetConfigure — id 1421
[Official docs](https://llamalab.com/automate/doc/block/appwidget_configure.html)

"App widget configure" in the UI. Extends `Action` directly, no version gates. Fields: `title` (string expression), `hostCategories` (numeric expression), `varInterfaceUri`, `varHostCategory` (VariableExpr, raw pass-through).

```
header, onComplete
title           (OBJECT ref, string expression, null)
hostCategories  (OBJECT ref, numeric expression, null)
varInterfaceUri (OBJECT ref, VariableExpr or null)
varHostCategory (OBJECT ref, VariableExpr or null)
```

## ArrayAdd — id 1009
[Official docs](https://llamalab.com/automate/doc/block/array_add.html)

"Add array element" in the UI. Extends `ArraySubscriptAction` extends `Action` -- `index`/`varArray` duplicated inline per this library's convention (not a shared Python base, since only ArrayAdd/ArrayRemove/ArraySet share them). Fields: `index` (numeric expression), `varArray` (VariableExpr), `value` (generic expression field, wrapped via `wrap_str`).

```
header, onComplete
index    (OBJECT ref, numeric expression, null)
varArray (OBJECT ref, VariableExpr or null)
value    (OBJECT ref, string expression, null)
```

## ArrayRemove — id 1010
[Official docs](https://llamalab.com/automate/doc/block/array_remove.html)

"Remove array element" in the UI. Same `ArraySubscriptAction` shape as `ArrayAdd`, but its own field is `varOldValue` (VariableExpr, raw pass-through) instead of a value to write.

```
header, onComplete
index       (OBJECT ref, numeric expression, null)
varArray    (OBJECT ref, VariableExpr or null)
varOldValue (OBJECT ref, VariableExpr or null)
```

## ArraySet — id 1011
[Official docs](https://llamalab.com/automate/doc/block/array_set.html)

"Set array element" in the UI. Identical wire shape to `ArrayAdd` (index/varArray/value) -- same fields, different UI semantics (overwrite vs. insert).

```
header, onComplete
index    (OBJECT ref, numeric expression, null)
varArray (OBJECT ref, VariableExpr or null)
value    (OBJECT ref, string expression, null)
```

## AssistRequest — id 1013
[Official docs](https://llamalab.com/automate/doc/block/assist_request.html)

"Assist request" in the UI. Extends `Action` directly, all version gates satisfied at version 114. Fields: `title` (string expression), `visibility` (numeric expression), then eight VariableExpr fields (raw pass-through): `varPackageName`, `varActivityClassName`, `varIntentAction`, `varIntentCategories`, `varIntentUri`, `varIntentMimeType`, `varIntentExtras`, `varWebUri`.

```
header, onComplete
title                  (OBJECT ref, string expression, null)
visibility              (OBJECT ref, numeric expression, null)
varPackageName          (OBJECT ref, VariableExpr or null)
varActivityClassName    (OBJECT ref, VariableExpr or null)
varIntentAction         (OBJECT ref, VariableExpr or null)
varIntentCategories     (OBJECT ref, VariableExpr or null)
varIntentUri            (OBJECT ref, VariableExpr or null)
varIntentMimeType       (OBJECT ref, VariableExpr or null)
varIntentExtras         (OBJECT ref, VariableExpr or null)
varWebUri               (OBJECT ref, VariableExpr or null)
```

## AtmosphericPressure — id 1014
[Official docs](https://llamalab.com/automate/doc/block/atmospheric_pressure.html)

"Atmospheric pressure" in the UI. Extends `SensorLevelDecision` extends `LevelDecision` extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative, not onComplete. No extra fields beyond `minLevel`/`maxLevel`/`varLevel` (same shape as `AmbientLight`/`AmbientTemperature`).

```
header
onPositive, onNegative, continuity
minLevel (OBJECT ref, numeric expression, null)
maxLevel (OBJECT ref, numeric expression, null)
varLevel (OBJECT ref, VariableExpr or null)
```

## AtomicAdd — id 1253
[Official docs](https://llamalab.com/automate/doc/block/atomic_add.html)

"Atomic add" in the UI. Extends `AtomicAction` extends `Action` -- `varAtomic` duplicated inline per this library's convention (shared by AtomicAdd/AtomicClearAll/AtomicCompareAndStore/AtomicLoad/AtomicStore, not modeled as a shared Python base). Fields: `varAtomic` (VariableExpr), `delta` (numeric expression).

```
header, onComplete
varAtomic (OBJECT ref, VariableExpr or null)
delta     (OBJECT ref, numeric expression, null)
```

## AtomicClearAll — id 1254
[Official docs](https://llamalab.com/automate/doc/block/atomic_clear_all.html)

"Atomic clear all" in the UI. Extends `Action` directly -- no extra fields at all (clears every atomic-variable register for the flow, no configuration).

```
header, onComplete
```

## AtomicCompareAndStore — id 1255
[Official docs](https://llamalab.com/automate/doc/block/atomic_cas.html)

"Atomic compare and store" in the UI. Extends `AtomicDecision` extends `Decision` -- onPositive/onNegative, not onComplete. `varAtomic`/`expect` duplicated inline per this library's convention (see `AtomicAdd`).

```
header
onPositive, onNegative
varAtomic (OBJECT ref, VariableExpr or null)
expect    (OBJECT ref, generic expression, null)
```

## AtomicLoad — id 1256
[Official docs](https://llamalab.com/automate/doc/block/atomic_load.html)

"Atomic load" in the UI. Extends `AtomicAction` extends `Action` -- `varAtomic` duplicated inline (see `AtomicAdd`). Single field: `varAtomic` (VariableExpr) -- loads the previously atomically-stored value back into this variable.

```
header, onComplete
varAtomic (OBJECT ref, VariableExpr or null)
```

## AtomicStore — id 1257
[Official docs](https://llamalab.com/automate/doc/block/atomic_store.html)

"Atomic store" in the UI. Extends `AtomicAction` extends `Action` -- `varAtomic` duplicated inline (see `AtomicAdd`). Single field: `varAtomic` (VariableExpr) -- atomically stores this variable's current value.

```
header, onComplete
varAtomic (OBJECT ref, VariableExpr or null)
```

## AttentionLight — id 1205
[Official docs](https://llamalab.com/automate/doc/block/attention_light.html)

"Attention light" in the UI. Extends `SetStateAction` extends `Action` -- `state` duplicated inline per this library's convention (not modeled as a shared Python base, same as `AtomicAction`). Fields, in order: `state` (generic expression, inherited from SetStateAction), `color` (generic expression, this block's own).

```
header, onComplete
state (OBJECT ref, generic expression, null)
color (OBJECT ref, generic expression, null)
```

## AudioDeviceConnected — id 1329
[Official docs](https://llamalab.com/automate/doc/block/audio_device_connected.html)

"Audio device connected?" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. All fields below are version-gated in the app (some require version>=110) but this library always writes version 114, so every gate is always satisfied and every field is always present.

```
header
onPositive, onNegative, continuity
deviceType, deviceMode, deviceBrand, deviceAddress (OBJECT ref, generic expression, null)
varConnectedDeviceType, varConnectedDeviceMode, varConnectedDeviceBrand,
varConnectedDeviceAddress, varConnectedDeviceId (OBJECT ref, VariableExpr or null)
```

## AudioDeviceRecording — id 1349
[Official docs](https://llamalab.com/automate/doc/block/audio_device_recording.html)

"Audio device recording?" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity.

```
header
onPositive, onNegative, continuity
deviceType, deviceBrand, audioSource (OBJECT ref, generic expression, null)
varRecordingDeviceType, varRecordingDeviceBrand, varRecordedAudioSource (OBJECT ref, VariableExpr or null)
```

## AudioPlayerControl — id 1152
[Official docs](https://llamalab.com/automate/doc/block/audio_player_control.html)

"Audio player control" in the UI. Extends `Action` directly. The `position` field is version-gated (version>=79) in the app but this library always writes version 114, so it is always present.

```
header, onComplete
command, position, method, packageName, className (OBJECT ref, generic expression, null)
```

## AudioRecordStart — id 1015
[Official docs](https://llamalab.com/automate/doc/block/audio_record_start.html)

"Start audio recording" in the UI. Extends `IntermittentAction` extends `Action` -- onComplete/continuity. `audioDeviceId` (version>=110) and `focus` (version>=80) are version-gated in the app but this library always writes version 114, so both are always present. `notificationChannelId` has a pre-77 compatibility-wrapping branch in the app's reader that never triggers at version 114, so it is read/written as a plain generic expression here.

```
header, onComplete, continuity
source, audioDeviceId, focus, encoding, quality, maxDuration,
notificationChannelId, targetPath (OBJECT ref, generic expression, null)
varAudioFile (OBJECT ref, VariableExpr or null)
```

## AudioRecordStop — id 1016
[Official docs](https://llamalab.com/automate/doc/block/audio_record_stop.html)

"Stop audio recording" in the UI. Extends `Action` directly -- no extra fields (stops whatever recording `AudioRecordStart` started).

```
header, onComplete
```

## AudioStreamMuted — id 1317
[Official docs](https://llamalab.com/automate/doc/block/audio_stream_muted.html)

"Audio stream muted?" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. Single field: `stream` (generic expression).

```
header
onPositive, onNegative, continuity
stream (OBJECT ref, generic expression, null)
```

## AudioStreamSetMute — id 1318
[Official docs](https://llamalab.com/automate/doc/block/audio_stream_set_mute.html)

"Set audio stream mute" in the UI. Extends `SetStateAction` extends `Action` -- `state` duplicated inline (see `AttentionLight`). Fields, in order: `state` (inherited from SetStateAction), `stream`, `playSound`, `showPopup` (this block's own).

```
header, onComplete
state, stream, playSound, showPopup (OBJECT ref, generic expression, null)
```

## AudioVolume — id 1017
[Official docs](https://llamalab.com/automate/doc/block/audio_volume.html)

"Audio volume" in the UI. Extends `LevelDecision` extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity/minLevel/maxLevel/varLevel. Single extra field: `stream` (generic expression), written after varLevel.

```
header
onPositive, onNegative, continuity
minLevel, maxLevel (OBJECT ref, numeric expression, null)
varLevel (OBJECT ref, VariableExpr or null)
stream (OBJECT ref, generic expression, null)
```

## AudioVolumeSet — id 1018
[Official docs](https://llamalab.com/automate/doc/block/audio_volume_set.html)

"Set audio volume" in the UI. Extends `Action` directly. Fields, in order: `stream`, `level`, `playSound`, `showPopup` (all generic expressions).

```
header, onComplete
stream, level, playSound, showPopup (OBJECT ref, generic expression, null)
```

## BarcodeScan — id 1411
[Official docs](https://llamalab.com/automate/doc/block/barcode_scan.html)

"Scan barcode" in the UI. Extends `Action` directly. Fields, in order: `uri`, `formats` (generic expressions), `varRawValues`, `varFormats`, `varBoundingBoxes` (VariableExpr output vars).

```
header, onComplete
uri, formats (OBJECT ref, generic expression, null)
varRawValues, varFormats, varBoundingBoxes (OBJECT ref, VariableExpr or null)
```

## BatteryCharging — id 1369
[Official docs](https://llamalab.com/automate/doc/block/battery_charging.html)

"Battery charging?" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. Single field: `varUntilFullyCharged` (VariableExpr output var).

```
header
onPositive, onNegative, continuity
varUntilFullyCharged (OBJECT ref, VariableExpr or null)
```

## BatteryProperties — id 1370
[Official docs](https://llamalab.com/automate/doc/block/battery_properties.html)

"Battery properties" in the UI. Extends `Action` directly. 9 output-variable fields, in order: `varCapacity`, `varRemainingPercent`, `varRemainingCharge`, `varRemainingEnergy`, `varUsageCurrentNow`, `varUsageCurrentAverage`, `varVoltage`, `varTemperature`, `varTechnology` (all VariableExpr).

```
header, onComplete
varCapacity, varRemainingPercent, varRemainingCharge, varRemainingEnergy,
varUsageCurrentNow, varUsageCurrentAverage, varVoltage, varTemperature,
varTechnology (OBJECT ref, VariableExpr or null)
```

## BluetoothDeviceActiveSet — id 1383
[Official docs](https://llamalab.com/automate/doc/block/bluetooth_device_active_set.html)

"Set active Bluetooth device" in the UI. Extends `Decision` directly (no continuity field, like `AndroidVersion`/`ActivityStartResult`). Fields, in order: `profile` (generic expression), `deviceAddress`, `deviceName` (both wrapped so plain Python strings can be passed directly, like `BluetoothDeviceConnected`).

```
header
onPositive, onNegative
profile (OBJECT ref, generic expression, null)
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDeviceBondCreate — id 1371
[Official docs](https://llamalab.com/automate/doc/block/bluetooth_device_bond_create.html)

"Create Bluetooth device bond" in the UI. Extends `Decision` directly (no continuity field). Fields, in order: `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`).

```
header
onPositive, onNegative
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDeviceBondRemove — id 1393
[Official docs](https://llamalab.com/automate/doc/block/bluetooth_device_bond_remove.html)

"Remove Bluetooth device bond" in the UI. Extends `Decision` directly (no continuity field). Fields, in order: `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`).

```
header
onPositive, onNegative
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDeviceConnect — id 1211
[Official docs](https://llamalab.com/automate/doc/block/bluetooth_device_connect.html)

"Connect Bluetooth device" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. Fields, in order: `profile` (generic expression), `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`).

```
header
onPositive, onNegative, continuity
profile (OBJECT ref, generic expression, null)
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDeviceDisconnect — id 1270
[Official docs](https://llamalab.com/automate/doc/block/bluetooth_device_disconnect.html)

"Disconnect Bluetooth device" in the UI. Extends `Action` directly. Fields, in order: `profile` (generic expression), `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`).

```
header, onComplete
profile (OBJECT ref, generic expression, null)
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDevicePick — id 1154
[Official docs](https://llamalab.com/automate/doc/block/bluetooth_device_pick.html)

"Pick Bluetooth device" in the UI. Extends `ActivityDecision` extends `Decision` -- onPositive/onNegative, not onComplete. `ActivityDecision`'s own fields (`timeout`, `startActivity`, `notificationChannelId`) duplicated inline per this library's convention (see `ActivityStartResult`), followed by this block's own fields. `deviceClass` (version>=39) and `pairedOnly` (version>=108) are version-gated in the app but this library always writes version 114, so both are always present.

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
deviceClass, pairedOnly (OBJECT ref, generic expression, null)
varDeviceName, varDeviceAddress, varDeviceClass (OBJECT ref, VariableExpr or null)
```

## BluetoothDeviceScan — id 1277
[Official docs](https://llamalab.com/automate/doc/block/bluetooth_device_scan.html)

"Scan Bluetooth devices" in the UI. Extends `Action` directly. `connectableOnly` (version>=97), `varDeviceAdvertisements` (version>=54), `varDeviceRssis` (version>=52) are version-gated in the app but this library always writes version 114, so all are always present.

```
header, onComplete
mode, deviceClass, connectableOnly, pairedOnly (OBJECT ref, generic expression, null)
varDeviceNames, varDeviceAddresses, varDeviceAdvertisements, varDeviceRssis (OBJECT ref, VariableExpr or null)
```

## BluetoothGattRead — id 1372
[Official docs](https://llamalab.com/automate/doc/block/bluetooth_gatt_read.html)

"Read Bluetooth GATT characteristic" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. Fields, in order: `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`), `serviceUuid`, `serviceInstanceId`, `characteristicUuid`, `characteristicInstanceId`, `valueFormat`, `valueOffset` (generic expressions), `varResult` (VariableExpr output var).

```
header
onPositive, onNegative, continuity
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
serviceUuid, serviceInstanceId, characteristicUuid, characteristicInstanceId,
valueFormat, valueOffset (OBJECT ref, generic expression, null)
varResult (OBJECT ref, VariableExpr or null)
```

## BroadcastReceive — id 1022
[Official docs](https://llamalab.com/automate/doc/block/broadcast_receive.html)

"Broadcast received" in the UI. Extends `Action` directly -- onComplete only, no continuity. Fields, in order: `action` (required string expression, wrap_str -- Automate raises `RequiredArgumentNullException` at runtime if null, so this library requires it too), `categories` (nullable expression, an array of category strings -- passed through raw, not wrap_str'd), `uriScheme`, `uriAuthority`, `uriPath`, `mimeType` (nullable string expressions, wrap_str), `useSticky` (nullable boolean-valued expression, wrap_bool -- same "encode as DoubleExpr(1.0/0.0), not the raw boxed-Boolean wire type" rule as `WifiSetState`), then 5 output-variable fields: `varBroadcastAction`, `varBroadcastCategories`, `varBroadcastUri`, `varBroadcastMimeType`, `varBroadcastExtras` (VariableExpr).

```
header
onComplete
action (OBJECT ref, StringExpr -- required, non-null)
categories (OBJECT ref, generic expression, null)
uriScheme, uriAuthority, uriPath, mimeType (OBJECT ref, StringExpr or null)
useSticky (OBJECT ref, DoubleExpr 1.0/0.0 or null)
varBroadcastAction, varBroadcastCategories, varBroadcastUri,
varBroadcastMimeType, varBroadcastExtras (OBJECT ref, VariableExpr or null)
```

## BroadcastSend — id 1023
[Official docs](https://llamalab.com/automate/doc/block/broadcast_send.html)

"Broadcast" in the UI. Extends `Action` directly, mirroring the IntentAction field layout inline (same shape as `ActivityStart`) -- onComplete only, no continuity. Unlike `ActivityStart`, no field is required. Fields, in order: `packageName`, `className`, `action`, `uri`, `mimeType` (nullable string expressions, wrap_str), `categories` (nullable expression, array of strings, raw pass-through), `extras` (nullable expression, a bundle, raw pass-through), `flags` (nullable numeric-valued expression, wrap_double).

```
header
onComplete
packageName, className, action, uri, mimeType (OBJECT ref, StringExpr or null)
categories (OBJECT ref, generic expression, null)
extras (OBJECT ref, generic expression, null)
flags (OBJECT ref, DoubleExpr or null)
```

## CallAnswer — id 1024
[Official docs](https://llamalab.com/automate/doc/block/call_answer.html)

"Answer call" in the UI. Extends `Action` directly -- no extra fields at all (answers the current ringing call, no configuration).

```
header
onComplete
```

## CallEnd — id 1025
[Official docs](https://llamalab.com/automate/doc/block/call_end.html)

"End call" in the UI. Extends `Action` directly -- no extra fields at all (ends the current call, no configuration).

```
header
onComplete
```

## CallIncoming — id 1026
[Official docs](https://llamalab.com/automate/doc/block/call_incoming.html)

"Call incoming" in the UI. Extends `IntermittentAction` directly, flattening the abstract `CallEvent` base's fields inline (same shared layout also used by `CallOutgoing`) -- onComplete/continuity, then `phoneNumber` (wrap_str), `subscriptionId` (wrap_double), `varPhoneNumber`, `varSubscriptionId` (VariableExpr, raw pass-through). Fires when an incoming call is detected (ringing/answered/missed).

```
header
onComplete, continuity
phoneNumber (OBJECT ref, StringExpr or null)
subscriptionId (OBJECT ref, DoubleExpr or null)
varPhoneNumber, varSubscriptionId (OBJECT ref, VariableExpr or null)
```

## CallNumber — id 1027
[Official docs](https://llamalab.com/automate/doc/block/call_number.html)

"Call number" in the UI. Extends `Action` directly, flattening the abstract `DialerAction` base's 3 fields inline plus its own `flags` field -- onComplete only, no continuity. `phoneNumber` is required (wrap_str -- the real app throws `RequiredArgumentNullException` at runtime if it resolves to null). `subscriptionId`, `simSlotIndex`, `flags` are optional (all wrap_double).

```
header
onComplete
phoneNumber (OBJECT ref, StringExpr -- required, non-null)
subscriptionId, simSlotIndex, flags (OBJECT ref, DoubleExpr or null)
```

## CallOutgoing — id 1028
[Official docs](https://llamalab.com/automate/doc/block/call_outgoing.html)

"Call outgoing" in the UI. Same shared `CallEvent` field layout as `CallIncoming` (extends `IntermittentAction` directly) -- fires when an outgoing call is placed.

```
header
onComplete, continuity
phoneNumber (OBJECT ref, StringExpr or null)
subscriptionId (OBJECT ref, DoubleExpr or null)
varPhoneNumber, varSubscriptionId (OBJECT ref, VariableExpr or null)
```

## CallState — id 1029
[Official docs](https://llamalab.com/automate/doc/block/call_state.html)

"Call state?" in the UI. Extends `IntermittentDecision` directly -- onPositive/onNegative/continuity, then `state` (a call-state constant: idle/ringing/offhook) and `subscriptionId` (both wrap_double).

```
header
onPositive, onNegative, continuity
state, subscriptionId (OBJECT ref, DoubleExpr or null)
```

## CellSignalLevel — id 1030
[Official docs](https://llamalab.com/automate/doc/block/cell_signal_level.html)

"Cell signal level" in the UI. Extends `LevelDecision` extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity/minLevel/maxLevel/varLevel from the base (same shape as `BatteryLevel`), plus one field of its own: `subscriptionId` (wrap_double).

```
header
onPositive, onNegative, continuity
minLevel, maxLevel (OBJECT ref, generic expression, null)
varLevel (OBJECT ref, VariableExpr or null)
subscriptionId (OBJECT ref, DoubleExpr or null)
```

## CaptureImage — id 1031
[Official docs](https://llamalab.com/automate/doc/block/capture_image.html)

"Capture image" in the UI. Extends `ActivityDecision` extends `Decision` directly (onPositive/onNegative, no continuity -- same family as `AppPick`), flattening `ActivityDecision`'s `timeout`/`startActivity`/`notificationChannelId` (raw pass-through) inline, then adding its own `packageName`/`targetPath` (wrap_str) and `varImageFile` (VariableExpr, raw pass-through).

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
packageName, targetPath (OBJECT ref, StringExpr or null)
varImageFile (OBJECT ref, VariableExpr or null)
```

## ComposeEmail — id 1034
[Official docs](https://llamalab.com/automate/doc/block/compose_email.html)

"Compose email" in the UI. Extends `EmailAction` extends `Action` directly, flattening `EmailAction`'s 6 fields inline (same convention as `CallIncoming` flattens `CallEvent`), plus its own `packageName` -- onComplete only, no continuity. `to`/`cc`/`bcc`/`attachments` are multi-value expressions, raw pass-through (not wrap_str). `subject`/`message`/`packageName` are plain string expressions, wrap_str. No field is required.

```
header
onComplete
to, cc, bcc (OBJECT ref, generic multi-value expression, null)
subject, message (OBJECT ref, StringExpr or null)
attachments (OBJECT ref, generic multi-value expression, null)
packageName (OBJECT ref, StringExpr or null)
```

## ComposeMms — id 1035
[Official docs](https://llamalab.com/automate/doc/block/compose_mms.html)

"Compose MMS" in the UI. Extends `Action` directly -- onComplete only, no continuity. `phoneNumber` is a multi-value expression, raw pass-through. `subject`/`message`/`packageName` are plain string expressions, wrap_str. `attachment` is a single file-path expression, raw pass-through. No field is required.

```
header
onComplete
phoneNumber (OBJECT ref, generic multi-value expression, null)
subject, message (OBJECT ref, StringExpr or null)
attachment (OBJECT ref, generic expression, null)
packageName (OBJECT ref, StringExpr or null)
```

## ComposeSms — id 1036
[Official docs](https://llamalab.com/automate/doc/block/compose_sms.html)

"Compose SMS" in the UI. Extends `Action` directly -- onComplete only, no continuity. `phoneNumber` is a multi-value expression, raw pass-through. `message`/`packageName` are plain string expressions, wrap_str. No field is required.

```
header
onComplete
phoneNumber (OBJECT ref, generic multi-value expression, null)
message, packageName (OBJECT ref, StringExpr or null)
```

## ContactQuery — id 1037
[Official docs](https://llamalab.com/automate/doc/block/contact_query.html)

"Contact query" in the UI. Extends `Decision` directly (onPositive/onNegative, no continuity -- same family as `AppPick`). `queryValue`/`valueType` are plain string expressions, wrap_str. The remaining 8 fields are VariableExpr output bindings, raw pass-through: `varDisplayName`, `varNickname`, `varCompany`, `varPhoneNumber`, `varEmail`, `varPostalAddress`, `varGroups`, `varUri`.

```
header
onPositive, onNegative
queryValue, valueType (OBJECT ref, StringExpr or null)
varDisplayName, varNickname, varCompany, varPhoneNumber, varEmail,
varPostalAddress, varGroups, varUri (OBJECT ref, VariableExpr or null)
```

## ContactPick — id 1038
[Official docs](https://llamalab.com/automate/doc/block/contact_pick.html)

"Contact pick" in the UI. Extends `ActivityDecision` extends `Decision` directly (onPositive/onNegative, no continuity -- same family as `CaptureImage`), flattening `ActivityDecision`'s `timeout`/`startActivity`/`notificationChannelId` (raw pass-through) inline, then adding one field of its own: `varContactUri` (VariableExpr, raw pass-through).

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
varContactUri (OBJECT ref, VariableExpr or null)
```

## ContentRead — id 1039
[Official docs](https://llamalab.com/automate/doc/block/content_read.html)

"Read content" in the UI. Extends `Action` directly -- onComplete only, no continuity. `sourceUri` is required (wrap_str -- `RequiredArgumentNullException` at runtime if null). `targetPath` is optional (wrap_str). Then 3 VariableExpr output fields, raw pass-through: `varContentFile`, `varContentDisplayName`, `varContentMimeType`.

```
header
onComplete
sourceUri (OBJECT ref, StringExpr -- required, non-null)
targetPath (OBJECT ref, StringExpr or null)
varContentFile, varContentDisplayName, varContentMimeType (OBJECT ref, VariableExpr or null)
```

## ContentPick — id 1040
[Official docs](https://llamalab.com/automate/doc/block/content_pick.html)

"Content pick" in the UI. Extends `ActivityDecision` extends `Decision` directly (onPositive/onNegative, no continuity -- same family as `ContactPick`), flattening `ActivityDecision`'s `timeout`/`startActivity`/`notificationChannelId` (raw pass-through) inline, then adding `mimeType` (wrap_str), `persistent` (a boolean-valued expression, wrap_bool), `varContentUri` and `varContentMimeType` (VariableExpr, raw pass-through).

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
mimeType (OBJECT ref, StringExpr or null)
persistent (OBJECT ref, DoubleExpr or null)
varContentUri, varContentMimeType (OBJECT ref, VariableExpr or null)
```

## ContentShared — id 1041
[Official docs](https://llamalab.com/automate/doc/block/content_shared.html)

"Content shared" in the UI. Extends `Action` directly -- onComplete only, no continuity. `title`/`mimeType` are plain string expressions (wrap_str). `multiple` is a boolean-valued expression (wrap_bool). Then 4 VariableExpr output fields, raw pass-through: `varContentText`, `varContentSubject`, `varContentUri`, `varContentMimeType`. No field is required.

```
header
onComplete
title, mimeType (OBJECT ref, StringExpr or null)
multiple (OBJECT ref, DoubleExpr or null)
varContentText, varContentSubject, varContentUri, varContentMimeType (OBJECT ref, VariableExpr or null)
```

## ContentView — id 1042
[Official docs](https://llamalab.com/automate/doc/block/content_view.html)

"View content" in the UI. Extends `Action` directly -- onComplete only, no continuity. `uri` is required (wrap_str -- `RequiredArgumentNullException` at runtime if null). Optional `mimeType`/`packageName` (wrap_str) and `chooser` (a boolean-valued expression, wrap_bool).

```
header
onComplete
uri (OBJECT ref, StringExpr -- required, non-null)
mimeType, packageName (OBJECT ref, StringExpr or null)
chooser (OBJECT ref, DoubleExpr or null)
```

## DatePick — id 1043
[Official docs](https://llamalab.com/automate/doc/block/date_pick.html)

"Date pick" in the UI. Extends `ActivityDecision` extends `Decision` directly (onPositive/onNegative, no continuity -- same family as `ContentPick`), flattening `ActivityDecision`'s `timeout`/`startActivity`/`notificationChannelId` (raw pass-through) inline, then adding `title` (wrap_str), `style` and `initialTimestamp` (both wrap_double, a unix timestamp in seconds), and `varTimestamp` (VariableExpr, raw pass-through).

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
title (OBJECT ref, StringExpr or null)
style, initialTimestamp (OBJECT ref, DoubleExpr or null)
varTimestamp (OBJECT ref, VariableExpr or null)
```

## RingtoneGet — id 1044
[Official docs](https://llamalab.com/automate/doc/block/ringtone_get.html)

"Get ringtone" in the UI. Extends `RingtoneAction` extends `Action` directly, flattening `RingtoneAction`'s `ringtoneType` field inline (wrap_double, a ringtone-type constant: 1/2/4), plus its own `varSoundUri` (VariableExpr, raw pass-through) -- onComplete only, no continuity.

```
header
onComplete
ringtoneType (OBJECT ref, DoubleExpr or null)
varSoundUri (OBJECT ref, VariableExpr or null)
```

## RingtoneSet — id 1045
[Official docs](https://llamalab.com/automate/doc/block/ringtone_set.html)

"Set ringtone" in the UI. Extends `RingtoneAction` extends `Action` directly, same family as `RingtoneGet`, flattening `ringtoneType` inline (wrap_double), plus its own required `soundUri` (wrap_str -- `RequiredArgumentNullException` at runtime if null).

```
header
onComplete
ringtoneType (OBJECT ref, DoubleExpr or null)
soundUri (OBJECT ref, StringExpr -- required, non-null)
```

## DeviceDocked — id 1047
[Official docs](https://llamalab.com/automate/doc/block/device_docked.html)

"Device docked?" in the UI. Extends `IntermittentDecision` directly -- onPositive/onNegative/continuity, plus one field of its own: `modes` (a dock-mode bitmask, wrap_double).

```
header
onPositive, onNegative, continuity
modes (OBJECT ref, DoubleExpr or null)
```

## DeviceLock — id 1048
[Official docs](https://llamalab.com/automate/doc/block/device_lock.html)

"Lock device" in the UI. Extends `Action` directly -- no extra fields at all (locks the device now, no configuration).

```
header
onComplete
```

## DeviceOrientation — id 1049
[Official docs](https://llamalab.com/automate/doc/block/device_orientation.html)

"Device orientation" in the UI. Extends `IntermittentDecision` directly -- onPositive/onNegative/continuity, then `targetAzimuth`/`targetPitch`/`targetRoll`/`tolerance` (all wrap_double), then 3 VariableExpr output fields, raw pass-through: `varCurrentAzimuth`, `varCurrentPitch`, `varCurrentRoll`.

```
header
onPositive, onNegative, continuity
targetAzimuth, targetPitch, targetRoll, tolerance (OBJECT ref, DoubleExpr or null)
varCurrentAzimuth, varCurrentPitch, varCurrentRoll (OBJECT ref, VariableExpr or null)
```

## DeviceUnlocked — id 1050
[Official docs](https://llamalab.com/automate/doc/block/device_unlocked.html)

"Device unlocked?" in the UI. Extends `IntermittentDecision` directly -- onPositive/onNegative/continuity, no extra fields of its own at all.

```
header
onPositive, onNegative, continuity
```

## DialNumber — id 1051
[Official docs](https://llamalab.com/automate/doc/block/dial_number.html)

"Dial number" in the UI. Extends `DialerAction` extends `Action` directly, flattening `DialerAction`'s 3 fields inline (same as `CallNumber`, but with no extra field of its own and no required field) -- onComplete only, no continuity.

```
header
onComplete
phoneNumber (OBJECT ref, StringExpr or null)
subscriptionId, simSlotIndex (OBJECT ref, DoubleExpr or null)
```

## DialogChoice — id 1052
[Official docs](https://llamalab.com/automate/doc/block/dialog_choice.html)

"Choice dialog" in the UI. Extends `ActivityDecision` extends `Decision` directly (onPositive/onNegative, no continuity -- same family as `DatePick`). Flattens `ActivityDecision`'s `timeout`/`startActivity`/`notificationChannelId` (raw pass-through) inline, then adds `title` (wrap_str), `choiceTitles`/`choiceDescriptions`/`preselected` (multi-value expressions, raw pass-through), `multiselect`/`noselect`/`sort` (boolean-valued expressions, wrap_bool), and `varSelectedIndices` (VariableExpr, raw pass-through).

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
title (OBJECT ref, StringExpr or null)
choiceTitles, choiceDescriptions (OBJECT ref, generic multi-value expression, null)
multiselect, noselect (OBJECT ref, DoubleExpr or null)
preselected (OBJECT ref, generic multi-value expression, null)
sort (OBJECT ref, DoubleExpr or null)
varSelectedIndices (OBJECT ref, VariableExpr or null)
```

## DialogConfirm — id 1053
[Official docs](https://llamalab.com/automate/doc/block/dialog_confirm.html)

"Confirm dialog" in the UI. Extends `ActivityDecision` extends `Decision` directly, same family as `DialogChoice`. Flattens `ActivityDecision`'s `timeout`/`startActivity`/`notificationChannelId` (raw pass-through) inline, then adds `title`/`message`/`positive`/`negative` (wrap_str) and `linkify` (a bitmask, wrap_double).

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
title, message (OBJECT ref, StringExpr or null)
linkify (OBJECT ref, DoubleExpr or null)
positive, negative (OBJECT ref, StringExpr or null)
```

## DialogInput — id 1054
[Official docs](https://llamalab.com/automate/doc/block/dialog_input.html)

"Input dialog" in the UI. Extends `ActivityDecision` extends `Decision` directly, same family as `DialogConfirm`. Flattens `ActivityDecision`'s `timeout`/`startActivity`/`notificationChannelId` (raw pass-through) inline, then adds `title`/`regex`/`hint`/`prepopulate` (wrap_str), `inputType` (wrap_double), `suggestions` (multi-value expression, raw pass-through), and `varResultText` (VariableExpr, raw pass-through).

**Caught by real-device verification, not source-reading alone**: the first implementation (aider-generated) silently dropped the `timeout`/`startActivity`/`notificationChannelId` write/read calls entirely -- since there is no Python `ActivityDecision` base class in this library (each concrete block flattens those 3 fields inline), a `super().write_fields()` call only reaches `Decision` and does *not* write them for free. The bug produced a byte stream 3 fields short, which Automate rejected outright ("Failed to read flow") even though every field was merely absent, not malformed. Every other `ActivityDecision`-family block already explicitly writes/reads those 3 fields -- this is the one place it was missed, caught immediately because step 4 of the methodology (real-device import) is not skippable.

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
title (OBJECT ref, StringExpr or null)
inputType (OBJECT ref, DoubleExpr or null)
regex, hint, prepopulate (OBJECT ref, StringExpr or null)
suggestions (OBJECT ref, generic multi-value expression, null)
varResultText (OBJECT ref, VariableExpr or null)
```

## DictionaryPut — id 1055
[Official docs](https://llamalab.com/automate/doc/block/dictionary_put.html)

"Dictionary put" in the UI. Extends `DictionarySubscriptAction` extends `Action` directly, flattening the base's `key` (generic expression, raw pass-through), `varDictionary` (VariableExpr, required -- `RequiredVariableMissingException` at runtime if null), and `varOldValue` (VariableExpr, raw pass-through) inline, plus its own `value` (generic expression, raw pass-through) and `type` (a conversion-type name, wrap_str) -- onComplete only, no continuity.

```
header
onComplete
key (OBJECT ref, generic expression, null)
varDictionary (OBJECT ref, VariableExpr -- required, non-null)
varOldValue (OBJECT ref, VariableExpr or null)
value (OBJECT ref, generic expression, null)
type (OBJECT ref, StringExpr or null)
```

## DictionaryRemove — id 1056
[Official docs](https://llamalab.com/automate/doc/block/dictionary_remove.html)

"Dictionary remove" in the UI. Same `DictionarySubscriptAction` base as `DictionaryPut`, with no extra fields of its own.

```
header
onComplete
key (OBJECT ref, generic expression, null)
varDictionary (OBJECT ref, VariableExpr -- required, non-null)
varOldValue (OBJECT ref, VariableExpr or null)
```

## DurationPick — id 1057
[Official docs](https://llamalab.com/automate/doc/block/duration_pick.html)

"Duration pick" in the UI. Extends `ActivityDecision` extends `Decision` directly, same family as `DialogConfirm`. Flattens `ActivityDecision`'s `timeout`/`startActivity`/`notificationChannelId` (raw pass-through) inline, then adds `title` (wrap_str), `signed`/`showSeconds` (wrap_bool), `initialDuration` (wrap_double, seconds), and `varDuration` (VariableExpr, raw pass-through).

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
title (OBJECT ref, StringExpr or null)
signed, showSeconds (OBJECT ref, DoubleExpr or null)
initialDuration (OBJECT ref, DoubleExpr or null)
varDuration (OBJECT ref, VariableExpr or null)
```

## Literal / expression types

Not full blocks, but the wrapper types used for field values — see [[Format Specification]]#literal--expression-wrapper-types for the wire shapes.

| type_id | name | used for |
|---|---|---|
| 106 | StringExpr (`K3.W`) | plain string literals (package names, messages, URLs, ...) |
| 104 | DoubleExpr (`K3.J`) | plain numeric literals (`Delay`'s duration); also used to encode boolean-valued expression fields as 1.0/0.0 (see `WifiSetState` above) |
| 102 | VariableExpr (`I3.l`) | variable name/reference fields |
| 1 | BooleanExpr (boxed `java.lang.Boolean`) | a raw boxed boolean value — does **not** implement `InterfaceC1601v0`, so it cannot be used directly wherever an expression field is expected (confirmed the hard way, see `WifiSetState` above); included in this library for completeness/round-tripping, not recommended for writing new fields |

## Extending this list

Automate has several hundred block types in total — the full registry is in `Q3/g.java` in the decompiled sources (not included in this repo; see [[Reverse Engineering Notes]] for how to get and decompile the APK yourself). Adding a new block means repeating the same process: read the decompiled field-serialization order, cross-check against the live block-editor UI, then verify the generated file against a real Automate install before trusting it. See [[Reverse Engineering Notes]] for the full methodology.
