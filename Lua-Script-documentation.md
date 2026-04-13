ComputerPresence reads from the Lua script given by
* the `-file` command line parameter
* the `presence.file` system property
* or `presence.lua` in the working directory if none provided.

This Lua script must return a `function` that will get called every tick.

For every tick, that function will get called to update the Discord RPC as scheduled by ComputerPresence.

---

# `TICK_RATE: number`

Defines the delay between tick executions in milliseconds.

Default: `3000`

This value is read only once during script initialization. Any changes made at runtime are ignored.

---

# `presence: DiscordPresenceApi`

This object exposes the API used to control Discord Rich Presence and access system information.

For reference on Discord’s activity model:
https://discord.com/developers/docs/social-sdk/classdiscordpp_1_1Activity.html

---

## Debug / Utility

### `sayHi(): void`
Prints `Hello!` to the console.

Used to verify that LuaJava bindings are working correctly.

---

## Rich Presence Fields

### `setDetails(details: string): void`
Sets the "details" field of the RPC.
Typically describes the user’s current activity.

### `setState(state: string): void`
Sets the "state" field of the RPC.
Often used for secondary context (e.g., location, task status).

### `setType(type: "PLAYING" | "STREAMING" | "LISTENING" | "WATCHING" | "CUSTOM" | "COMPETING"): void`
Sets the activity type.
This affects how the Rich Presence is displayed in Discord.

---

## Timestamps

### `setTimestampStart(timestamp: number): void`
Sets the start timestamp of the activity (Unix epoch milliseconds).

### `setTimestampEnd(timestamp: number): void`
Sets the end timestamp of the activity (Unix epoch milliseconds).

---

## Images and Tooltips

### `setLargeText(text: string): void`
Sets the tooltip text shown when hovering over the large image.

### `setSmallText(text: string): void`
Sets the tooltip text shown when hovering over the small image.

### `setLargeImageKey(key: string): void`
Sets the large image key used to show in the RPC.

### `setSmallImageKey(key: string): void`
Sets the small image key used to show in the RPC.

Note:
Image keys must link to a valid URL.

---

## Party Information

### `setCurrentPartySize(size: number): void`
Sets the current "party" size.
If max size is not set, it will be initialized to the current size.

### `setMaxPartySize(size: number): void`
Sets the maximum "party" size.
If current size is not set, it will be initialized to the max size.

---

## Buttons

### Button A

#### `setButtonALabel(label: string): void`
Sets the label for Button A.

#### `setButtonAUrl(url: string): void`
Sets the URL for Button A.

### Button B

#### `setButtonBLabel(label: string): void`
Sets the label for Button B.

#### `setButtonBUrl(url: string): void`
Sets the URL for Button B.

> [!NOTE]
> If any button is partially configured, placeholder values will be used:
>  - Label: `"Unknown"`
>  - URL: `"https://www.google.com"`

---

## System Access

### `getPlatform(): Platform`
Returns information about the current platform/operating system environment.

### `getSystemInfo(): oshi.ffm.SystemInfo`
Returns system information via OSHI:
https://github.com/oshi/oshi

---

## Networking / Utilities

### `httpRequest(url: string, requestParams: { method: "GET" | "POST" | "PUT" | "DELETE" | "HEAD", payload?: string }): java.net.http.HttpResponse`
Performs an HTTP request.

Parameters:
- `url`: Target endpoint
- `method`: HTTP method
- `payload`: The request body; required if and only if the methods are "POST" and "PUT"

### `jsonDecode(contents: string): any`
Parses a JSON string into a Lua table.