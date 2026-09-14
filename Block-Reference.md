# Block Reference

Every block type `automate_flo` currently supports, with its Automate UI name, numeric type ID, Java inheritance chain, and exact field layout. All 13 have a real fixture in `tests/fixtures/` that was pushed to an actual Automate 1.53.2 install via adb and confirmed accepted (see [[Testing]]).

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

## Literal / expression types

Not full blocks, but the wrapper types used for field values — see [[Format Specification]]#literal--expression-wrapper-types for the wire shapes.

| type_id | name | used for |
|---|---|---|
| 106 | StringExpr (`K3.W`) | plain string literals (package names, messages, URLs, ...) |
| 104 | DoubleExpr (`K3.J`) | plain numeric literals (`Delay`'s duration) |
| 102 | VariableExpr (`I3.l`) | variable name/reference fields |

## Extending this list

Automate has several hundred block types in total — the full registry is in `Q3/g.java` in the decompiled sources (not included in this repo; see [[Reverse Engineering Notes]] for how to get and decompile the APK yourself). Adding a new block means repeating the same process: read the decompiled field-serialization order, cross-check against the live block-editor UI, then verify the generated file against a real Automate install before trusting it. See [[Reverse Engineering Notes]] for the full methodology.
