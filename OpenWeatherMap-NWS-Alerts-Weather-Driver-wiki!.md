# Welcome to the OpenWeatherMap-NWS-Alerts-Weather-Driver wiki!

[Hubitat Community Discussion](https://community.hubitat.com/t/openweathermap-nws-alerts-weather-driver/38249)

This driver is a morph of the [DarkSky.net Weather Driver](https://github.com/HubitatCommunity/DarkSky.net-Weather-Driver) to use [OpenWeatherMap.org](https://OpenWeatherMap.org) and the [National Weather Service](https://weather.gov) (only for weather alerts).

This inital alpha release just attempts to recreate the same data as the previous driver it was created from. There are differences. Some of those are listed here:

<Table><TR><TD>DarkSky</TD><TD>OpenWeatherMap</TD><td>Comments</TD></TR>
<TR><TD>Probability of Precipitation</TD><TD>Preciptation volume</TD><TD>OWM does not provide PoP, only volume.</TD></TR>
<TR><TD>Ozone</TD><TD>------</TD><TD>OWM does not provide Ozone</TD></TR>
<TR><TD>Moon Phase</TD><TD>------</TD><TD>OWM does not provide the Moon Phase</TD></TR>
<TR><TD>Nearest Storm metrics</TD><TD>------</TD><TD>OWM does not provide nearest storm metrics</TD></TR>
<TR><TD>Weather Alerts</TD><TD>------</TD><TD>OWM does not provide Weather Alerts</TD></TR></Table>

Even though OWM does not provide Weather Alerts, this driver pulls in alerts for the US from the [National Weather Service](https://weather.gov).

Please report any bugs/issue in the [Hubitat Community Discussion](https://community.hubitat.com/t/openweathermap-nws-alerts-weather-driver/38249)