A time tracker is generally just a timer with annoted information.
You start it in the overview page by pressing the start button. Before starting you can either specify a simple comment or you choose an issue in the auto-complete dropdown, which opens when writing an issue number in the input. You can also start the time tracker directly from the issue views, either per context menu or with the available buttons.

There can only be __one__ active time tracker per user. The time tracker is always saved in the database and gets updated with every change in the form at the top of the overview page.

Besides stopping the timer the stop button does one of two actions depending whether there is a project selected or not. If there is no project selected, only a [[time log|Time-Logs]] will be generated according the information of the time tracker. The other case also generates a [[time booking|Time-Bookings]] for all the logged time of the [[timelog|Time-Logs]].

If you have disabled sum only rounding you will have an additional checkbox called round. With this you can control whether the current time tracker will be rounded on stopping. This affects only the [time booking|Time-Bookings]. Time logs are always the exact time you tracked (ignoring seconds). See the [settings|Plugin-Settings] for details about the rounding.
