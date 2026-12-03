[![English](https://img.shields.io/badge/lang-English-blue)](Quick-Setup) [![Русский](https://img.shields.io/badge/lang-Русский-lightgrey)](Быстрая-настройка)

# Quick Setup

The first page of the settings: the most used options of Fancy Tasks NG on one page. Each group has a button at the bottom that opens its full section.

To open the settings, right-click the task bar and choose **Configure Fancy Tasks NG…**

![Quick Setup, top part](images/en/quick-setup-1.png)

## Display

| Option | What it does |
|---|---|
| **Show icons only** / **Classic panel** | How a task button looks: only the app's icon, or the icon with the window title next to it. The pictures show the result. |
| **Icon size** | The size of the icons, in percent of the panel's thickness. |
| **Zoom the icon under the cursor** | The icon under the mouse grows a little. Only in the icons-only mode. |
| **Fill free space on panel** | The widget takes all free space on the panel. Only when the widget is on a panel. |
| **Center the icons on the panel** | With "Fill free space on panel", the icons stay in the middle of the panel instead of at its start. Only in the icons-only mode. |
| **Show the button border from the Plasma theme** | Draws the frame of the task buttons from the Plasma theme; what it looks like is up to the theme. |

The buttons **Task Layout** and **Task Styling** open the sections with the rest of these options.

## App Signals

**Enable** turns on everything apps can report on their buttons: audio playback, the number of notifications, the progress of an operation. Each signal is set up in [App Signals](App-Signals).

## Grouping of tasks

| Choice | Result |
|---|---|
| **Disabled** | Every window has its own button. |
| **Windows side by side** | Every window has its own button, and the buttons of one app stand next to each other. |
| **Combined into one button** | All windows of an app share one button. What a click on it does is set in [Task Actions](Task-Actions). |

More options: [Task List](Task-List).

## Tooltips

| Choice | Result |
|---|---|
| **With window thumbnails** | Hovering a button shows small live pictures of its windows. |
| **Without window thumbnails** | Hovering a button shows a list of its windows: icon and title. |

More options: [Tooltips](Tooltips).

![Quick Setup, bottom part](images/en/quick-setup-2.png)

## Window Indicators

Marks under the button that show how many windows a task has and which one is active.

| Choice | Result |
|---|---|
| **Line** | One line across the button for the active window, small dots beside it for the other windows. |
| **Dashes** | A short dash for every window. |
| **Dots** | A dot for every window; the active window's dot is bigger. |
| **None** | No indicators of Fancy Tasks NG: the buttons look as in Plasma's standard task manager. This is the default. |

**Group overlay from the Plasma theme** draws the "+" sign of the Plasma theme on the button of a group, as the standard task manager does. Only when the windows of an app are combined into one button.

Every size and color of the indicators is set in [Window Indicators](Window-Indicators).

## Mouse

**Close a task with a middle click**: the middle mouse button closes the window (all windows, for a group). In the icons-only mode it also offers a **Closing animation**: none, smoke or shatter.

All mouse actions: [Task Actions](Task-Actions).

## Keyboard

**Letter Jump** is a mode for switching to any window from the keyboard: a shortcut (Meta+J by default) shows a letter on every task button, and pressing the letter switches to that window. Esc or a timeout leaves the mode. Only in the icons-only mode; the picture above the option shows the letters. See [Letter Jump](Letter-Jump).

Keyboard shortcuts and the rest: [Task Actions](Task-Actions).
