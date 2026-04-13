# `Platform`
The `Platform` object exposes the operating system's environment to show in the RPC.

It exposes the following:
- open windows
- open processes
- mouse location
- monitor state
- idle time
- system uptime

This object can be retrieved via `presence:getPlatform()`.

### `systemInfo(): SystemInfo`
Returns the `SystemInfo` object. It shows the system uptime, system start time, and the idle time.

### `windowSystem(): WindowSystem`
Returns the `WindowSystem` object. It shows every open window and it can report the currently focused window.

### `processes(): ProcessSystem`
Returns the `ProcessSystem` object. It shows running processes in this system.

### `interaction(): InteractionSystem`
Returns the `InteractionSystem` object. It reports the current mouse location, and the monitor count and resolution.

---

# `SystemInfo`
The `SystemInfo` object reports the system information and the environment.

### `getSystemUptime(): java.time.Duration`
Returns the system uptime.

### `getSystemStartTime(): java.time.Instant`
Returns the time when this system started.

### `getIdleTime(): java.time.Duration`
Returns the idle time; how long is the user not interacting with the system.

---

# `WindowSystem`
The `WindowSystem` object reports the current state of the desktop environment and its windows.

### `getAllWindows(): {Window}`
Returns every window created in the user environment. This includes minimized or non-visible windows.

### `getOpenWindows(): {Window}`
Returns open windows created in the user environment. This excludes minimized or non-visible windows.

### `getFocusedWindow(): Window`
Returns the currently active or focused window.

---

# `Window`
The `Window` object represents displayable content that a user can interact with.

### `getTitle(): string`
Returns the title of this window, usually seen in the titlebar.

### `getInternalName(): string`
Returns the "internal name" of this window. In Windows for example, it returns the class name of this window.

### `getBounds(): Rectangle`
Returns the bounds of the window relative to the current monitor it's in. The x,y origin (0, 0) starts from the top-left.

### `getProcess(): java.lang.ProcessHandle`
Returns the underlying `ProcessHandle` or the owner of this window.

---

# `ProcessSystem`
The `ProcessSystem` objects reports the current state of the processes in this system.

### `getRunningProcesses(): {java.lang.ProcessHandle}`
Returns the currently running processes in this system.

---

# `InteractionSystem`
The `InteractionSystem` reports the user interaction state on this system.

### `hasMouseConnected(): boolean`
Checks if the user has a mouse connected.

### `getMouseLocation(): Point`
Returns the location of the mouse relative to the current monitor it's in. The x,y origin (0, 0) starts from the top-left.

### `getNumberOfMonitors(): number`
Returns the number of monitors this system has installed.

### `getScreenSize(monitor: number)`
Returns the screen size for the specified `monitor`.

---

# `Rectangle`
The `Rectangle` object represents a four-sided enclosed area in a 2D space.

### `x(): number`
Returns the x-coordinate of the top-left point of this rectangle.

### `y(): number`
Returns the y-coordinate of the top-left point of this rectangle.

### `width(): number`
Returns the width; or how much horizontal space this rectangle occupies.

### `height(): number`
Returns the height; or how much vertical space this rectangle occupies.

---

# `Point`
The `Point` object represents a position in a 2D space. It has no definite size.

### `x(): number`
Returns the x-coordinate; or the horizontal position of this point relative to the origin.

### `y(): number`
Returns the x-coordinate; or the vertical position of this point relative to the origin.

---

# `Dimension`
The `Dimension1 objects represents a size in a 2D space. It has no definite position nor is relative to the origin.

### `width(): number`
Returns the width; or how much horizontal space this occupies.

### `height(): number`
Returns the height; or how much vertical space this occupies.