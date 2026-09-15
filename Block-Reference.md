# Block Reference

Every block type `automate_flo` currently supports, with its Automate UI name, numeric type ID, Java inheritance chain, and exact field layout. All 25 have a real fixture in `tests/fixtures/` that was pushed to an actual Automate 1.53.2 install via adb and confirmed accepted (see [[Testing]]).

Fields marked "OBJECT ref, null" are legal to omit — Automate accepted every fixture below with these fields absent.

## FlowBeginning — id 1072

The flow's entry point. See [[Format Specification]] for its field layout (it's slightly different from every other block, since it's not an `Action` or `Decision`).

## AppKill — id 1221

"Kill app" in the UI. Extends `Action`.

```
header, onComplete
packageName   (StringExpr)
```

## ActivityStart — id 1001

"App start" in the UI. Extends `IntentAction` extends `Action`. Field order confirmed both from decompiled source (`IntentAction.r()`/`t()`) **and** by opening the real edit screen in the app — the on-screen field order (Package, Activity class, Action, Data URI, MIME type, Category, Extras, Flags) matches exactly.

```
header, onComplete
packageName, className, action, uri, mimeType, categories, extras, flags
  (all OBJECT refs; only packageName is non-null in the fixtures, as a StringExpr)
activityOptions   (OBJECT ref, null)
chooser           (OBJECT ref, null)
```

## Delay — id 1046

Extends `IntermittentAction` extends `Action`.

```
header, onComplete
continuity   (OBJECT ref, boxed Integer, null = default)
wakeup       (OBJECT ref, null = default true)
duration     (DoubleExpr — seconds)
```

## CarModeEnabled — id 1201

"Car mode enabled?" in the UI. Extends `IntermittentDecision` extends `Decision` — **no `onComplete`**, branches instead.

This is also, notably, **the mechanism Automate uses to detect Android Auto connecting** — there is no dedicated Android Auto / projection / headunit block anywhere in the app. Android Auto puts the phone into standard `UiModeManager` car mode, and this block is what reacts to that. Confirmed by searching "car"/"auto"/"usb" in the live block picker and in `strings.xml` — nothing Android-Auto-specific exists.

```
header
onPositive   (OBJECT ref — branch when car mode IS enabled)
onNegative   (OBJECT ref — branch when NOT enabled)
continuity   (OBJECT ref, boxed Integer, null = default)
```

## ToastShow — id 1120

"Show toast message" in the UI. Extends `IntermittentAction` extends `Action`.

```
header, onComplete
continuity   (OBJECT ref, null = default)
message      (StringExpr)
duration     (OBJECT ref, null = default)
```

## NotificationShow — id 1103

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

"Send SMS" in the UI. Extends `IntermittentAction` extends `Action`.

```
header, onComplete
continuity, phoneNumber, subscriptionId, message, multipartLimit, hidden
varMultipartCount   (VariableExpr or null)
```

## VariableAssign — id 1012

"Assign variable" in the UI. Extends `Action`.

```
header, onComplete
value      (expression)
variable   (VariableExpr — required at runtime; Automate throws
            RequiredVariableMissingException if null when the flow *runs*,
            though the file still imports fine without it)
```

## WifiNetworkConnected — id 1146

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

"Bluetooth device connected?" in the UI. Extends `IntermittentDecision` extends `Decision`.

```
header
onPositive, onNegative
continuity, deviceAddress, deviceName, deviceClass, pairedOnly
varConnectedDeviceAddress, varConnectedDeviceName, varConnectedDeviceClass
```

Leaving `deviceAddress`/`deviceName` both null matches "any device" in the UI — no device-picker interaction was needed to build a valid flow.

## BatteryLevel — id 1021

"Battery level" in the UI. Extends `LevelDecision` extends `IntermittentDecision` extends `Decision`.

```
header
onPositive, onNegative
continuity, minLevel, maxLevel
varLevel   (VariableExpr or null)
```

## HttpRequest — id 1087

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

"Expression" in the UI. Extends `Decision` **directly** — unlike every other Decision-family block above, it does NOT extend `IntermittentDecision` and has **no `continuity` field**. Confirmed both from the source's class declaration and empirically: writing a continuity object here (matching the shape of the other Decision blocks) misaligned every field after it and Automate flatly rejected the file with "Failed to read flow".

```
header
onPositive, onNegative
expression   (any expression object, e.g. StringExpr/DoubleExpr)
```

## Label — id 1288

"Label" in the UI. Extends `Action`. A connectable jump-target anchor with one extra field.

```
header, onComplete
value   (OBJECT ref, the label's name/id expression, null legal)
```

`Goto` (id 1287, the block that jumps *to* a `Label`) is **not implemented**. Its field layout is a `uvarint` count followed by that many object-refs into already-written `Label` nodes, plus a dynamic `labelValue` expression — meaningfully more involved than everything else added so far, and skipped for now. `Label` itself is still useful standalone as a no-op anchor reachable via any other block's `onComplete`.

## ClipboardSet — id 1033

"Set clipboard" in the UI. Extends `Action`.

```
header, onComplete
text, htmlText, uri, mimeType, label, sensitive   (all OBJECT refs, null legal)
```

At least one of `text`/`htmlText`/`uri` is needed for the block to do anything at runtime, but the file imports fine with all of them absent.

## ClipboardGet — id 1032

"Get clipboard" in the UI. Extends `IntermittentAction` extends `Action`.

```
header, onComplete
continuity
varContent   (VariableExpr or null)
```

## WifiEnabled — id 1147

"Wifi enabled?" in the UI. Extends `IntermittentDecision` extends `Decision` **directly** — no fields beyond the Decision base (onPositive, onNegative, continuity).

```
header
onPositive, onNegative, continuity
```

`BluetoothEnabled` (id 1155) is identical in shape — same base classes, zero extra fields.

## WifiSetState — id 1149

"Set wifi state" in the UI. Extends `SetStateAction` extends `Action`.

```
header, onComplete
state   (OBJECT ref, boolean-valued expression)
```

`BluetoothSetState` (id 1156) is identical in shape.

**Important:** `state` is typed `InterfaceC1601v0` like every other expression field and evaluated at runtime by truthiness (nonzero number or non-empty string = true) — it is **not** the raw boxed-`Boolean` wire type (id 1, `BooleanExpr` in this library's terms). A raw boxed `Boolean` does not implement `InterfaceC1601v0`, and Automate rejected a generated file that used one directly ("Failed to read flow"). Encode boolean state as `DoubleExpr(1.0)`/`DoubleExpr(0.0)` instead — this library's `WifiSetState(..., state=True/False)` constructor does this conversion for you.

## ScreenBrightness — id 1113

"Screen brightness" in the UI. Extends `LevelDecision` extends `IntermittentDecision` extends `Decision`.

```
header
onPositive, onNegative, continuity, minLevel, maxLevel, varLevel
scale, auto, varAuto, varAdjustment
```

## ScreenBrightnessSet — id 1114

"Set screen brightness" in the UI. Extends `Action`.

```
header, onComplete
level, scale, auto, adjustment
```

## DeviceKeepAwake — id 1115

"Keep device awake" in the UI. Extends `Action`.

```
header, onComplete
wakeState, wifiState, wakeup
```

## LogAppend — id 1093

"Append to log" in the UI. Extends `Action`.

```
header, onComplete
message, whenLogging
```

## AccessibilityButton — id 1334

"Accessibility button" in the UI. Extends `Action`. `displayId` is an
`OBJECT ref` field left null in every sample -- the live edit screen shows
no additional input fields, consistent with it being a picker with no
required selection.

```
header, onComplete
displayId (OBJECT ref, null)
```

## AccountGenericAdd — id 1236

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

"Account sync request" in the UI. Extends `Action` directly. Confirmed
null-safe on the real device.

```
header, onComplete
accountName (OBJECT ref, null)
accountType (OBJECT ref, null)
authority (OBJECT ref, null)
```

## AccountSyncSetState — id 1020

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

"Airplane mode enabled?" in the UI. Extends `IntermittentDecision` extends `Decision` **directly** — no fields beyond the Decision base (onPositive, onNegative, continuity).

```
header
onPositive, onNegative, continuity
```

Identical in shape to `WifiEnabled`/`BluetoothEnabled`.

## AirplaneModeSetState — id 1165

"Set airplane mode state" in the UI. Extends `SetStateAction` extends `Action`.

```
header, onComplete
state   (OBJECT ref, boolean-valued expression)
```

Identical in shape to `WifiSetState`/`BluetoothSetState` -- same boolean-expression encoding caveat applies (see `WifiSetState` above).

## Alarm — id 1210

"Alarm" in the UI. Extends `IntermittentDecision` extends `Decision` directly, plus one extra field: `varAlarmTimestamp`, a `VariableExpr` reference (or null) the block writes the next alarm's epoch-seconds trigger time into.

```
header
onPositive, onNegative, continuity
varAlarmTimestamp (OBJECT ref, VariableExpr or null)
```

Same raw pass-through convention as `LevelDecision`'s `varLevel` -- no wrapping, caller passes a `VariableExpr` instance or `None` directly.

## AlarmAdd — id 1182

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

"Alternative launch" in the UI. Extends `Action` directly -- one nullable `title` string-expression field.

```
header, onComplete
title (OBJECT ref, string expression, null)
```

## AmbientLight — id 1004

"Ambient light" in the UI. Extends `LevelDecision` extends `IntermittentDecision` extends `Decision` -- no extra fields beyond minLevel/maxLevel/varLevel. Identical in shape to `BatteryLevel`; the real class extends an intermediate `SensorLevelDecision` for its runtime sensor-polling behavior, but that adds no wire-serialized fields.

```
header
onPositive, onNegative, continuity
minLevel, maxLevel, varLevel
```

## AmbientTemperature — id 1005

"Ambient temperature" in the UI. Identical in shape to `AmbientLight`/`BatteryLevel` -- `LevelDecision`, no extra fields.

```
header
onPositive, onNegative, continuity
minLevel, maxLevel, varLevel
```

## AndroidVersion — id 1244

"Android version" in the UI. Extends `Decision` **directly** -- onPositive/onNegative, then its own minLevel/maxLevel/varLevel fields, but **no continuity field**. Same "Decision used directly" family as `ExpressionDecision`/`AccountPick`/`ActivityStartResult` -- despite sharing field *names* with `LevelDecision`, it is not a `LevelDecision` subclass on the wire (no continuity slot).

```
header
onPositive, onNegative
minLevel, maxLevel, varLevel
```

## AppClearCache — id 1235

"Clear app cache" in the UI. Extends `PackageAction` extends `Action` -- one `packageName` field. Identical in shape to `AppKill`.

```
header, onComplete
packageName (OBJECT ref, string expression -- literal wrapper via StringExpr)
```

## AppForeground — id 1006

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

"App installed?" in the UI. Extends `IntermittentDecision` directly, plus `packageName` (nullable string expression) and 8 variable-reference fields (raw `VariableExpr`, no wrapping): `varPackageName`, `varDisplayName`, `varVersionCode`, `varVersionName`, `varCacheSize`, `varDataSize`, `varCodeSize`, `varSourceDirs`. Several are version-gated in source (19/48/48/64/64/64/96) but all gates are always satisfied at this library's target version 114.

```
header
onPositive, onNegative, continuity
packageName (OBJECT ref, string expression, null)
varPackageName, varDisplayName, varVersionCode, varVersionName,
varCacheSize, varDataSize, varCodeSize, varSourceDirs (OBJECT ref, VariableExpr or null, x8)
```

## AppKillBackground — id 1008

"Kill app background" in the UI. Extends `PackageAction` extends `Action` -- one `packageName` field. Identical in shape to `AppClearCache`/`AppKill`.

```
header, onComplete
packageName (OBJECT ref, string expression -- literal wrapper via StringExpr)
```

## AppList — id 1305

"List apps" in the UI. Extends `Action` directly. Four optional numeric-expression fields (`flagsInclude`, `flagsExclude`, `states`, `categories` -- bitmask/enum values, wrapped via `wrap_double`), then two variable-reference fields (`varPackageNames`, `varDisplayNames`, raw pass-through).

```
header, onComplete
flagsInclude, flagsExclude, states, categories (OBJECT ref, numeric expression or null, x4)
varPackageNames, varDisplayNames (OBJECT ref, VariableExpr or null, x2)
```

## AppNotificationsEnabled — id 1242

"App notifications enabled?" in the UI. Extends `Decision` **directly** -- onPositive/onNegative only, no continuity, plus one `packageName` string-expression field. Same "Decision used directly" family as `AndroidVersion`/`ExpressionDecision`/`AccountPick`/`ActivityStartResult`.

```
header
onPositive, onNegative
packageName (OBJECT ref, string expression, null)
```

## AppNotificationsPriorityGet — id 1306

"Get app notifications priority" in the UI. Extends `Action` directly -- `packageName` (string expression), `varPriority` (VariableExpr, raw pass-through).

```
header, onComplete
packageName (OBJECT ref, string expression, null)
varPriority (OBJECT ref, VariableExpr or null)
```

## AppNotificationsPrioritySet — id 1307

"Set app notifications priority" in the UI. Extends `Action` directly -- `packageName` (string expression), `priority` (numeric expression, wrapped via `wrap_double`).

```
header, onComplete
packageName (OBJECT ref, string expression, null)
priority    (OBJECT ref, numeric expression, null)
```

## AppNotificationsSetState — id 1243

"Set app notifications state" in the UI. Extends `Action` directly -- `packageName` (string expression), `state` (boolean-valued expression, wrapped via `wrap_bool` -- same pattern as `WifiSetState`).

```
header, onComplete
packageName (OBJECT ref, string expression, null)
state       (OBJECT ref, boolean-valued expression via DoubleExpr 1.0/0.0, null)
```

## AppNotificationsVisibilityGet — id 1308

"Get app notifications visibility" in the UI. Extends `Action` directly -- `packageName` (string expression), `varVisibility` (VariableExpr, raw pass-through). Same shape as `AppNotificationsPriorityGet`.

```
header, onComplete
packageName   (OBJECT ref, string expression, null)
varVisibility (OBJECT ref, VariableExpr or null)
```

## AppNotificationsVisibilitySet — id 1309

"Set app notifications visibility" in the UI. Extends `Action` directly -- `packageName` (string expression), `visibility` (numeric expression, wrapped via `wrap_double`). Same shape as `AppNotificationsPrioritySet`.

```
header, onComplete
packageName (OBJECT ref, string expression, null)
visibility  (OBJECT ref, numeric expression, null)
```

## AppOpMode — id 1250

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

"Set app op mode" in the UI. Extends `PackageAction` extends `Action` -- `packageName` (string expression), then `opstr` (string expression, the app-op name), `mode` (numeric expression, wrapped via `wrap_double`).

```
header, onComplete
packageName (OBJECT ref, string expression, null)
opstr       (OBJECT ref, string expression, null)
mode        (OBJECT ref, numeric expression, null)
```

## AppPick — id 1237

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

"App widget configure" in the UI. Extends `Action` directly, no version gates. Fields: `title` (string expression), `hostCategories` (numeric expression), `varInterfaceUri`, `varHostCategory` (VariableExpr, raw pass-through).

```
header, onComplete
title           (OBJECT ref, string expression, null)
hostCategories  (OBJECT ref, numeric expression, null)
varInterfaceUri (OBJECT ref, VariableExpr or null)
varHostCategory (OBJECT ref, VariableExpr or null)
```

## ArrayAdd — id 1009

"Add array element" in the UI. Extends `ArraySubscriptAction` extends `Action` -- `index`/`varArray` duplicated inline per this library's convention (not a shared Python base, since only ArrayAdd/ArrayRemove/ArraySet share them). Fields: `index` (numeric expression), `varArray` (VariableExpr), `value` (generic expression field, wrapped via `wrap_str`).

```
header, onComplete
index    (OBJECT ref, numeric expression, null)
varArray (OBJECT ref, VariableExpr or null)
value    (OBJECT ref, string expression, null)
```

## ArrayRemove — id 1010

"Remove array element" in the UI. Same `ArraySubscriptAction` shape as `ArrayAdd`, but its own field is `varOldValue` (VariableExpr, raw pass-through) instead of a value to write.

```
header, onComplete
index       (OBJECT ref, numeric expression, null)
varArray    (OBJECT ref, VariableExpr or null)
varOldValue (OBJECT ref, VariableExpr or null)
```

## ArraySet — id 1011

"Set array element" in the UI. Identical wire shape to `ArrayAdd` (index/varArray/value) -- same fields, different UI semantics (overwrite vs. insert).

```
header, onComplete
index    (OBJECT ref, numeric expression, null)
varArray (OBJECT ref, VariableExpr or null)
value    (OBJECT ref, string expression, null)
```

## AssistRequest — id 1013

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

"Atmospheric pressure" in the UI. Extends `SensorLevelDecision` extends `LevelDecision` extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative, not onComplete. No extra fields beyond `minLevel`/`maxLevel`/`varLevel` (same shape as `AmbientLight`/`AmbientTemperature`).

```
header
onPositive, onNegative, continuity
minLevel (OBJECT ref, numeric expression, null)
maxLevel (OBJECT ref, numeric expression, null)
varLevel (OBJECT ref, VariableExpr or null)
```

## AtomicAdd — id 1253

"Atomic add" in the UI. Extends `AtomicAction` extends `Action` -- `varAtomic` duplicated inline per this library's convention (shared by AtomicAdd/AtomicClearAll/AtomicCompareAndStore/AtomicLoad/AtomicStore, not modeled as a shared Python base). Fields: `varAtomic` (VariableExpr), `delta` (numeric expression).

```
header, onComplete
varAtomic (OBJECT ref, VariableExpr or null)
delta     (OBJECT ref, numeric expression, null)
```

## AtomicClearAll — id 1254

"Atomic clear all" in the UI. Extends `Action` directly -- no extra fields at all (clears every atomic-variable register for the flow, no configuration).

```
header, onComplete
```

## AtomicCompareAndStore — id 1255

"Atomic compare and store" in the UI. Extends `AtomicDecision` extends `Decision` -- onPositive/onNegative, not onComplete. `varAtomic`/`expect` duplicated inline per this library's convention (see `AtomicAdd`).

```
header
onPositive, onNegative
varAtomic (OBJECT ref, VariableExpr or null)
expect    (OBJECT ref, generic expression, null)
```

## AtomicLoad — id 1256

"Atomic load" in the UI. Extends `AtomicAction` extends `Action` -- `varAtomic` duplicated inline (see `AtomicAdd`). Single field: `varAtomic` (VariableExpr) -- loads the previously atomically-stored value back into this variable.

```
header, onComplete
varAtomic (OBJECT ref, VariableExpr or null)
```

## AtomicStore — id 1257

"Atomic store" in the UI. Extends `AtomicAction` extends `Action` -- `varAtomic` duplicated inline (see `AtomicAdd`). Single field: `varAtomic` (VariableExpr) -- atomically stores this variable's current value.

```
header, onComplete
varAtomic (OBJECT ref, VariableExpr or null)
```

## AttentionLight — id 1205

"Attention light" in the UI. Extends `SetStateAction` extends `Action` -- `state` duplicated inline per this library's convention (not modeled as a shared Python base, same as `AtomicAction`). Fields, in order: `state` (generic expression, inherited from SetStateAction), `color` (generic expression, this block's own).

```
header, onComplete
state (OBJECT ref, generic expression, null)
color (OBJECT ref, generic expression, null)
```

## AudioDeviceConnected — id 1329

"Audio device connected?" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. All fields below are version-gated in the app (some require version>=110) but this library always writes version 114, so every gate is always satisfied and every field is always present.

```
header
onPositive, onNegative, continuity
deviceType, deviceMode, deviceBrand, deviceAddress (OBJECT ref, generic expression, null)
varConnectedDeviceType, varConnectedDeviceMode, varConnectedDeviceBrand,
varConnectedDeviceAddress, varConnectedDeviceId (OBJECT ref, VariableExpr or null)
```

## AudioDeviceRecording — id 1349

"Audio device recording?" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity.

```
header
onPositive, onNegative, continuity
deviceType, deviceBrand, audioSource (OBJECT ref, generic expression, null)
varRecordingDeviceType, varRecordingDeviceBrand, varRecordedAudioSource (OBJECT ref, VariableExpr or null)
```

## AudioPlayerControl — id 1152

"Audio player control" in the UI. Extends `Action` directly. The `position` field is version-gated (version>=79) in the app but this library always writes version 114, so it is always present.

```
header, onComplete
command, position, method, packageName, className (OBJECT ref, generic expression, null)
```

## AudioRecordStart — id 1015

"Start audio recording" in the UI. Extends `IntermittentAction` extends `Action` -- onComplete/continuity. `audioDeviceId` (version>=110) and `focus` (version>=80) are version-gated in the app but this library always writes version 114, so both are always present. `notificationChannelId` has a pre-77 compatibility-wrapping branch in the app's reader that never triggers at version 114, so it is read/written as a plain generic expression here.

```
header, onComplete, continuity
source, audioDeviceId, focus, encoding, quality, maxDuration,
notificationChannelId, targetPath (OBJECT ref, generic expression, null)
varAudioFile (OBJECT ref, VariableExpr or null)
```

## AudioRecordStop — id 1016

"Stop audio recording" in the UI. Extends `Action` directly -- no extra fields (stops whatever recording `AudioRecordStart` started).

```
header, onComplete
```

## AudioStreamMuted — id 1317

"Audio stream muted?" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. Single field: `stream` (generic expression).

```
header
onPositive, onNegative, continuity
stream (OBJECT ref, generic expression, null)
```

## AudioStreamSetMute — id 1318

"Set audio stream mute" in the UI. Extends `SetStateAction` extends `Action` -- `state` duplicated inline (see `AttentionLight`). Fields, in order: `state` (inherited from SetStateAction), `stream`, `playSound`, `showPopup` (this block's own).

```
header, onComplete
state, stream, playSound, showPopup (OBJECT ref, generic expression, null)
```

## AudioVolume — id 1017

"Audio volume" in the UI. Extends `LevelDecision` extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity/minLevel/maxLevel/varLevel. Single extra field: `stream` (generic expression), written after varLevel.

```
header
onPositive, onNegative, continuity
minLevel, maxLevel (OBJECT ref, numeric expression, null)
varLevel (OBJECT ref, VariableExpr or null)
stream (OBJECT ref, generic expression, null)
```

## AudioVolumeSet — id 1018

"Set audio volume" in the UI. Extends `Action` directly. Fields, in order: `stream`, `level`, `playSound`, `showPopup` (all generic expressions).

```
header, onComplete
stream, level, playSound, showPopup (OBJECT ref, generic expression, null)
```

## BarcodeScan — id 1411

"Scan barcode" in the UI. Extends `Action` directly. Fields, in order: `uri`, `formats` (generic expressions), `varRawValues`, `varFormats`, `varBoundingBoxes` (VariableExpr output vars).

```
header, onComplete
uri, formats (OBJECT ref, generic expression, null)
varRawValues, varFormats, varBoundingBoxes (OBJECT ref, VariableExpr or null)
```

## BatteryCharging — id 1369

"Battery charging?" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. Single field: `varUntilFullyCharged` (VariableExpr output var).

```
header
onPositive, onNegative, continuity
varUntilFullyCharged (OBJECT ref, VariableExpr or null)
```

## BatteryProperties — id 1370

"Battery properties" in the UI. Extends `Action` directly. 9 output-variable fields, in order: `varCapacity`, `varRemainingPercent`, `varRemainingCharge`, `varRemainingEnergy`, `varUsageCurrentNow`, `varUsageCurrentAverage`, `varVoltage`, `varTemperature`, `varTechnology` (all VariableExpr).

```
header, onComplete
varCapacity, varRemainingPercent, varRemainingCharge, varRemainingEnergy,
varUsageCurrentNow, varUsageCurrentAverage, varVoltage, varTemperature,
varTechnology (OBJECT ref, VariableExpr or null)
```

## BluetoothDeviceActiveSet — id 1383

"Set active Bluetooth device" in the UI. Extends `Decision` directly (no continuity field, like `AndroidVersion`/`ActivityStartResult`). Fields, in order: `profile` (generic expression), `deviceAddress`, `deviceName` (both wrapped so plain Python strings can be passed directly, like `BluetoothDeviceConnected`).

```
header
onPositive, onNegative
profile (OBJECT ref, generic expression, null)
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDeviceBondCreate — id 1371

"Create Bluetooth device bond" in the UI. Extends `Decision` directly (no continuity field). Fields, in order: `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`).

```
header
onPositive, onNegative
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDeviceBondRemove — id 1393

"Remove Bluetooth device bond" in the UI. Extends `Decision` directly (no continuity field). Fields, in order: `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`).

```
header
onPositive, onNegative
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDeviceConnect — id 1211

"Connect Bluetooth device" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. Fields, in order: `profile` (generic expression), `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`).

```
header
onPositive, onNegative, continuity
profile (OBJECT ref, generic expression, null)
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDeviceDisconnect — id 1270

"Disconnect Bluetooth device" in the UI. Extends `Action` directly. Fields, in order: `profile` (generic expression), `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`).

```
header, onComplete
profile (OBJECT ref, generic expression, null)
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
```

## BluetoothDevicePick — id 1154

"Pick Bluetooth device" in the UI. Extends `ActivityDecision` extends `Decision` -- onPositive/onNegative, not onComplete. `ActivityDecision`'s own fields (`timeout`, `startActivity`, `notificationChannelId`) duplicated inline per this library's convention (see `ActivityStartResult`), followed by this block's own fields. `deviceClass` (version>=39) and `pairedOnly` (version>=108) are version-gated in the app but this library always writes version 114, so both are always present.

```
header
onPositive, onNegative
timeout, startActivity, notificationChannelId (OBJECT ref, generic expression, null)
deviceClass, pairedOnly (OBJECT ref, generic expression, null)
varDeviceName, varDeviceAddress, varDeviceClass (OBJECT ref, VariableExpr or null)
```

## BluetoothDeviceScan — id 1277

"Scan Bluetooth devices" in the UI. Extends `Action` directly. `connectableOnly` (version>=97), `varDeviceAdvertisements` (version>=54), `varDeviceRssis` (version>=52) are version-gated in the app but this library always writes version 114, so all are always present.

```
header, onComplete
mode, deviceClass, connectableOnly, pairedOnly (OBJECT ref, generic expression, null)
varDeviceNames, varDeviceAddresses, varDeviceAdvertisements, varDeviceRssis (OBJECT ref, VariableExpr or null)
```

## BluetoothGattRead — id 1372

"Read Bluetooth GATT characteristic" in the UI. Extends `IntermittentDecision` extends `Decision` -- onPositive/onNegative/continuity. Fields, in order: `deviceAddress`, `deviceName` (both wrap_str, like `BluetoothDeviceConnected`), `serviceUuid`, `serviceInstanceId`, `characteristicUuid`, `characteristicInstanceId`, `valueFormat`, `valueOffset` (generic expressions), `varResult` (VariableExpr output var).

```
header
onPositive, onNegative, continuity
deviceAddress, deviceName (OBJECT ref, StringExpr or null)
serviceUuid, serviceInstanceId, characteristicUuid, characteristicInstanceId,
valueFormat, valueOffset (OBJECT ref, generic expression, null)
varResult (OBJECT ref, VariableExpr or null)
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
