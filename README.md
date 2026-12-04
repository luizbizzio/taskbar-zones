# Taskbar Zones

[![Windhawk users](https://windhawk-badges.luizbizzio.workers.dev/badges/taskbar-zones/users.svg?icon=windhawk&labelMode=short)](https://windhawk.net/mods/taskbar-zones)
[![Windhawk rating](https://windhawk-badges.luizbizzio.workers.dev/badges/taskbar-zones/rating.svg?icon=windhawk&labelMode=short)](https://windhawk.net/mods/taskbar-zones)
[![Mod version](https://windhawk-badges.luizbizzio.workers.dev/badges/taskbar-zones/version.svg?icon=windhawk)](https://windhawk.net/mods/taskbar-zones)

Organize your **Windows 11 taskbar** into two adaptive zones. Keep each app on the side you choose, even when you open or close it.

![Taskbar Zones](assets/taskbar-zones-cover.png)

## Features

- **Two adaptive zones:** Choose the left or right side for each app. Icons use the available taskbar space.
- **Easy drag and drop:** Move apps between zones or change their order.
- **Icon spacing:** Adjust the space between app icons separately for each zone.
- **Ungrouped windows:** Windows of one app stay next to each other and move together, including with **Disable grouping on the taskbar**.
- **Saved layout:** Keep your app zones and, optionally, their custom order after restarting Explorer or your PC.
- **Centered alignment:** With Windows taskbar alignment set to Center, the main group stays centered independently of the right zone when space allows. It shifts left if necessary to keep both zones visible.
- **Custom layout:** Adjust the gap before the notification area, including negative values down to -20.
- **Multiple monitors:** Each compatible taskbar calculates its own usable area.
- **Widget-aware layout:** Automatically detect Taskbar System Info and keep app icons clear of supported taskbar widgets without moving the widgets themselves.

## Installation

1. Install [Windhawk](https://windhawk.net/) if you do not already have it.
2. Search for [Taskbar Zones](https://windhawk.net/mods/taskbar-zones) in Windhawk.
3. Click **Install**.

## How to use

1. Set your Windows 11 taskbar alignment to **Left** or **Center**. The mod follows this Windows setting automatically.
2. Drag an app icon across the middle gap to move it to the other side.
3. Drag icons within the same zone to reorder them.
4. Open the mod settings to adjust the layout.

Your app zones are always saved. You can choose whether to save the custom app order after apps close or Explorer restarts.

## Optional widget reservations

If a widget needs its own space, you can add its exact XAML `Name` under **Additional reserved widget names (advanced)**. Separate names with commas or semicolons (up to 12). You can leave this setting empty.

Taskbar System Info is detected automatically, so you do not need to add its name.

A named widget must be visible inside the taskbar's `RootGrid`, outside the app list and system tray. Its width must be between 8 DIP and the smaller of 650 DIP or 60% of the taskbar width. It must fit before the tray. Do not add names of icon decorations or overlays.

## Compatibility and limitations

- Designed for the **Windows 11** taskbar.
- With **Left** alignment, Start, Search, Task View and Widgets are placed at the left edge. With **Center** alignment, the main group is centered and Widgets stays in its native position. If you previously used **Keep system buttons on the left** with Windows set to Center, switch Windows to **Left** to restore the previous layout.
- Your Windows pinned apps are not changed.
- With **Remember app order after closing** disabled, custom order is kept only while app buttons remain present on a taskbar. Reappearing apps join the end of their assigned zone. The initial order after an Explorer restart follows Windows, including pinned apps. Zone assignments are still saved. This mode does not distinguish pinned from unpinned apps.
- Do not enable **Taskbar Split** together with this mod. Both mods reposition the same taskbar buttons.
- Other tools that move the same taskbar buttons or reserve their space may conflict with this mod.
- If the taskbar is too crowded to fit both zones, Windows' normal layout is used until space is available again.
- Negative **Gap before tray** values move the right zone toward or into the notification area. The minimum value is -20 and the default is 8. Use small adjustments first: large negative values may overlap tray icons or interfere with clicks. The right edge stays within the taskbar, and reserved widgets keep their existing clearance.
- Negative icon spacing narrows the buttons. At large negative values, the right edge of the hover highlight or of a badge can be cut off.
- Windows of the same app keep the order Windows gives them. They cannot be reordered among themselves or placed on different sides.
- Secondary monitors show only the app buttons that Windows puts on each taskbar.
- Windows updates may affect compatibility.

## Troubleshooting

If the layout does not work as expected, try disabling other mods that move or resize taskbar buttons. Then disable and enable Taskbar Zones in Windhawk.

If tray icons overlap or clicks do not work as expected, increase **Gap before tray** or reset it to the default value of 8.

If you find a bug, [open an issue](https://github.com/luizbizzio/taskbar-zones/issues). Include your Windows version, mod version, what happened, and the steps to reproduce it. Mention whether you use multiple monitors or other taskbar mods.

## Author and license

**Taskbar Zones** is maintained by **Luiz Bizzio**. It is a separate, modified version of [Taskbar Split by Arkadiusz (Artllex)](https://github.com/Artllex/taskbar-split), with saved app zones, cross-zone dragging, and multi-monitor support.

Licensed under **GPL-3.0**; see [LICENSE](LICENSE). Full source attribution and copyright notices are retained in the mod source file.
