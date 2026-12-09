# Changelog

TAK98 versions. Newest first.

## 2.1.1
- Fixed: Windows 98 could stop with "A fatal exception 0D has occurred" after the network dropped (for example a PC Card Wi-Fi adapter losing its signal) while TAK98 kept trying to reconnect to the TAK Server. TAK98 now lets Windows end each connection attempt by itself instead of cancelling it
- When the server cannot be reached, TAK98 waits longer between tries: 10, 20, 40 and 80 seconds, then every 2 minutes, and back to 10 seconds once it connects again
- The log (LOGS\TAK98.LOG) and status bar now give the reason a connection failed, for example "connect failed (10051 - network unreachable)"

## 2.1.0
- Draw and send lines, areas, boxes and circles; see drawings and routes from other TAK users
- Navigate to any marker, contact or point, with distance, bearing and a turn arrow
- Go to an MGRS grid or lat/lon (key G or the GO TO button)
- Send data packages to the server, to people on the server, or directly over the mesh
- Gateway option: relay between the mesh, the TAK Server and the radio
- Geofence alerts when anyone enters or leaves an area
- Packet radio through a KISS TNC on a second serial port (amateur or government operation)
- USGS Shaded Relief map and a Hydrography overlay
- Option: set the PC clock from the GPS
- Diagnostic log (LOGS\TAK98.LOG) with crash details
- TAK98 logo: program icon, About box and a short startup splash (red in night mode)
- Night mode also dims the Send button, chat-room list, list headings, status bar and map labels
- Routing: road directions online (OSRM) or offline from OpenStreetMap road data (main roads for a whole state, all roads for chosen areas), off-road straight legs, TAK routes (b-m-r) sent and received, turn-by-turn instructions and automatic rerouting
- Channels: turn TAK Server channels on and off, and follow changes made elsewhere
- Certificates: enroll with a username and password, expiry warning, and advice when the server certificate does not match its address; accepts a server certificate with a critical key usage list (fixes TLS error 57)
- Contacts and map items on separate tabs, a dark theme, and per-alert settings with your own WAV sounds
- Contact list columns: drag to move or resize; show or hide Team/Type, Range, Brg, Age, Speed, Course, Grid, Via and CoT type
- Names on the map: all, auto (hides names that would overlap) or off (View > Map labels, or L)
- Route > Download maps along the route: map tiles in a strip along the route for offline use
