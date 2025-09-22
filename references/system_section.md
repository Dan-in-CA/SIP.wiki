# System Section

The system section holds basic SIP configuration options needed for proper operation.

![](./images/opt_system.png)

<a name="set-system-name"></a>
<table><tbody><tr><td>
System Name

</td><td>

Enter a unique descriptive name for the system. Naming the system is useful when working with several controllers. When the system name has been changed from the default \(SIP\) it will be displayed in the page header.
<a name="set-location"></a>
</td></tr><tr><td>

Location

</td><td>

Enter a city, postal code, or GPS coordinates. It is not currently used by the core SIP software but it may be helpful when working with multiple controllers.
<a name="select-language"></a>
</td></tr><tr><td>
Language

</td><td>

The language option can change the language used in the web interface  

1. Click the downward arrow at the right of the language field to display a list of available languages.  
2. Click the language you wish to use in the interface.  
3. Click the **Submit Changes** button at the bottom of the page.  

After restarting, the UI will appear in the chosen language.
<a name="clock-format"></a>
</td></tr><tr><td>
24-hour clock

</td><td>

Un check the box to select the 12 hour, AM/PM format.
<a name="http-port"></a>
</td></tr><tr><td>
HTTP port

</td><td>

Enter the port number you wish to use, e.g. 8080.  
80 is the default for web pages. If the port number has been changed you will need to add a colon \(:\) followed by the new port number to SIP's URL to reconnect.

</td></tr><tr><td>

HTTP IP address

</td><td>

The default supports both IPv4 and IPv6. It should not need to be changed.
<a name="use-pigpio"></a>
</td></tr><tr><td>
Use pigpio

</td><td>

Allows SIP to use the pigpio library if it is installed instead of the default RPi.GPIO library.
<a name="set-water-scaling"></a>
</td></tr><tr><td>
Water scaling

</td><td>

This is a global % adjustment of scheduled irrigation times. It can also be changed on the home page using the **Water Level** button and by plugins.

</td></tr></tbody>
</table>

[Wiki Home](home)