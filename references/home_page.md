# Home Page

The main page for controlling and monitoring SIP's operation.

![home page](./images/home_page.png)

## Control buttons

<table><tbody><tr><td>

System on - System off

</td><td>

Controls overall SIP operation. Can be used to suspend SIP during during part of the year but allow other apps on the system to continue running.

</td></tr><tr><td>

Normal - Water level

</td><td>

Opens a dialog to adjust global irrigation times \(%\). Also indicates when an adjustment is in effect.

</td></tr><tr><td>

Active - Rain delay

</td><td>

Opens a dialog for setting hours of rain delay.

</td></tr><tr><td>

Auto - Manual

</td><td>

Switches between normal, automatic mode, and manual mode.-   Auto mode runs scheduled irrigation programs. The timeline is visible.
-   Manual mode preempts regular irrigation programs and replaces the timeline with buttons for switching stations on and off. 
-   Optional minute, second **\(MM:SS\)** fields allow for setting a specific duration. Otherwise a station will remain on until the On/Off button is clicked or SIP is returned to Auto mode.

</td></tr></tbody></table>  
 
## Timeline

The timeline includes features for monitoring SIP's operation in real time. The timeline is a table with a row for each station.

<table><tbody><tr><td>

Timeline header

</td><td>

Includes:  
-   Text showing the day and date being viewed
-   **&lt;&lt;Prev Day** button for viewing irrigation history
-   **Today** button for viewing current SIP activity in real time
-   **Next Day&gt;&gt;** button for viewing future irrigation schedules

</td></tr><tr><td>

Timeline body

</td><td>

Includes:  
-   A column of station names.
-   A column of status boxes. 
    -   The status box is red when the station is off,  
    -   dark green with the station's duration when the station is scheduled but pending,  
    -   bright green with a count down of the remaining time when a station is running.
-   A group of 24 hours columns that that include:
    -   Event markers that are color coded by program. Markers for future events are indicated by diagonal white strips. Markers of past events are a solid color. Hover the mouse pointer over an event marker to open a tool tip with program, start time and end time.
    -   With the Today view selected, current time is indicated by a red vertical line that gradually sweeps across the hour columns.

</td></tr><tr><td>

Timeline footer

</td><td>

Holds a timeline legend that relates program colors to names or numbers.

</td></tr></tbody></table>  

## Stop All Stations button

The **Stop All Stations** button cancels the currently running program.


**Related information**  
[Options page](options_page)  
[programs page](programs_page)  
[wiki Home](home)