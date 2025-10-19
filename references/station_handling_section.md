# Station Handling Section

The Station Handling Section includes options for setting the number of stations, timing, and logic related settings.

![](./images/opt_station_handling.png)

<a name="sequential"></a>
<table><tbody><tr><td>
Sequential

</td><td>

**Sequential mode** runs stations one at a time. If the box is unchecked the system will be in **Concurrent mode** and all stations in a program will run at the same time.
<a name="individual-duration"></a>
</td></tr><tr><td>
Individual Duration

</td><td>

By default all stations in an irrigation program share the same duration \(run time\) Selecting this option allows each station in a program to have an individual run time.
<a name="station-extensions"></a>
</td></tr><tr><td>
Station extensions

</td><td>

Adds more stations. Each extension increases the number of stations by 8.
<a name="station-delay"></a>
</td></tr><tr><td>
Station delay

</td><td>

Adds seconds of delay to a station's start time. Can be up to 240 seconds (4 minutes).
<a name="active-low-relay"></a>
</td></tr><tr><td>
Active low relay

</td><td>

Inverts Raspberry Pi pin logic. On pins are low and off pins are high. If using a relay plugin, use the plugin's setting for high or low setting.
<a name="master-on-delay"></a>
</td></tr><tr><td>
Master on delay

</td><td>

Adjusts master station start time by up to plus or minus 60 seconds. If a negative value is entered the master will start before stations that activate it..
<a name="master-off-delay"></a>
</td></tr><tr><td>
Master off delay

</td><td>

Adjusts master stop time by up to plus or minus 60 seconds.

</td></tr></tbody>
</table>**Related information**  

[Options page](options_page)  
[Wiki Home](home)

