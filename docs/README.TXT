TAK98 2.1.1 - a TAK client for Windows 98
==========================================

One program, TAK98.EXE (about 640 KB). No installer, no .NET, no runtimes.
Runs on Windows 98 / 98 SE / ME (also 95 with the Winsock 2 update, NT4,
2000, XP). Built for a CF-27 class machine (Pentium II, 64 MB+),
including use in a vehicle mount.

FIXED IN 2.1.1
  - Fixed: Windows 98 could stop with "A fatal exception 0D has occurred"
    after the network dropped (for example a PC Card Wi-Fi adapter losing
    its signal) while TAK98 kept trying to reconnect to the TAK Server.
    TAK98 now lets Windows end each connection attempt by itself instead
    of cancelling it.
  - When the server cannot be reached, TAK98 waits longer between tries:
    10, 20, 40 and 80 seconds, then every 2 minutes. Once it connects
    again it goes back to 10 seconds.
  - The log (LOGS\TAK98.LOG) and status bar now give the reason a
    connection failed, for example "connect failed (10051 - network
    unreachable)" or "connect timed out (10060 - no answer)".

NEW IN 2.1.0
  - Draw and send lines, areas, boxes and circles; see the drawings and
    routes other TAK users make.
  - Navigate to any marker, contact or point: distance, bearing and a
    "turn left/right" arrow based on your direction of travel.
  - Go to an MGRS grid or lat/lon (key G or the GO TO button).
  - Send data packages: to the server, to people on the server, or straight
    to people on the mesh.
  - Gateway option: relay between the mesh, the TAK Server and the radio,
    so phones on the vehicle Wi-Fi reach the server through TAK98.
  - Geofence alerts when anyone (you included) enters or leaves an area.
  - Packet radio through a KISS TNC on a second serial port (amateur or
    government operation).
  - USGS Shaded Relief map and a Hydrography overlay (rivers and lakes).
  - Option: set the PC clock from the GPS.
  - Diagnostic log (LOGS\TAK98.LOG) with crash details.
  - TAK98 logo: program icon, Help > About picture and a short splash
    at start (red version in night mode). Click the splash to close it.
  - Night mode now also dims the Send button, chat-room list, contact
    list headings, status bar text and map labels (R&B, hints).

ADDED SINCE THE FIRST 2.1.0 RELEASE (still 2.1.0)
  - Server channels: File > Server channels lists the TAK Server channels
    (groups) your certificate is in. Tick the ones you want, click Apply.
    The status bar shows how many are on (CH 3/5); click it to open the
    list. Changes made on another device with the same certificate show up
    by themselves.
  - Get a certificate from the server: File > Get certificate from server.
  - Works with server certificates that mark "Extended Key Usage" as
    critical (this failed with TLS error 57), with clearer TLS messages.
  - Warns in chat when your client certificate expires within 30 days.
  - Contacts and Map items: the list has two tabs. Contacts are TAK users;
    Map items are markers, server feeds and everything else.
  - Dark theme (Settings > Dark theme).
  - Alerts and sounds: turn each alert's sound on or off and pick your own
    WAV file for it. New-user sounds are only for TAK users now, not for
    every map item.
  - Routing: road directions online, and offline from road data you
    download; TAK routes you draw, send and follow; straight legs for
    off-road. See ROUTING.

INSTALL / UPGRADE
  1. Copy TAK98.EXE into its folder, e.g. C:\TAK98 (replace the old EXE;
     your settings in TAK98.INI are kept).
  2. Set the clock - date, time AND time zone - or tick "Set the PC clock
     from the GPS" in Settings. Certificate checks and TAK stale times
     depend on it.
  3. Run TAK98.EXE. Settings are under File > Settings.

  TAK98 keeps these next to the EXE:
    TAK98.INI     settings              MARKERS.TXT  your markers
    SHAPES.TXT    your drawings         TILES\       map cache
    ICONSETS\     imported iconsets     PACKAGES\    data packages
    LOGS\         TAK98.LOG diagnostics (always), COT*.LOG if CoT logging is on

THE SCREEN
  Left: big buttons.  Middle: map.  Right: list.  Bottom: chat.
  The list has two tabs: Contacts (TAK users: they send a contact endpoint
  or team) and Map items (markers, feeds, imports). Clicking something on
  the map switches to its tab.
  Drag the bar between map and chat (up/down) or map and list (left/right)
  to resize; the dotted grips mark them. View menu hides list or chat.
  List columns: drag a column heading left or right to move it, drag its
  edge to resize it. Right-click the headings (or View > Contact list
  columns) to show or hide Team/Type, Range, Brg, Age, Speed, Course,
  Grid (MGRS), Via and CoT type; Callsign always stays. "Reset columns"
  puts them back. The layout is saved.

  +  / -     zoom (mouse wheel and +/- keys too)
  FOLLOW     keep the map centered on you (dragging the map turns it off)
  TRK UP     map turns so your direction of travel is up (needs a GPS and
             movement over about 2 mph; a red N arrow shows north)
  NIGHT      red-on-black display
  RINGS      range rings around you
  R & B      range & bearing: tap the start, then the end point
  TRAIL      breadcrumb trails
  DRAW       draw a line, area, box or circle (see DRAWINGS)
  MARK       drop a marker at your position or the map center
  GO TO      jump to an MGRS grid or lat/lon
  911        send 911 Alert / In Contact / Ring The Bell, or cancel yours

  Map: drag to pan, tap a marker to select it. Right-click - or on the
  touchscreen hold a finger still for about a second - for: drop marker,
  navigate here, measure, center, copy coordinates; on a contact: chat,
  navigate to, range & bearing, delete your marker; on a drawing:
  geofence alerts, delete/hide.
  Top-left: callsign, MGRS, lat/lon, GPS state. Top-right (GPS): speed and
  heading. Bottom-right: scale and zoom. Status bar: cursor position.
  Names on the map: View > Map labels, or the L key to step through them:
  All names; Auto, which leaves out a name that would cover another one
  (handy when zoomed out); or Off, where only the selected contact keeps
  its name. Your own name and selected contacts come first.

NAVIGATION
  Right-click a contact or marker > Navigate to (or the contact list's
  right-click menu, or "Navigate here" anywhere on the map, or Go to with
  "Navigate to it"). A blue dashed line runs to the target and the panel at
  the bottom shows name, distance and bearing. While you are moving the big
  arrow and the text tell you which way to turn; when stopped the arrow
  points at the target on the map. "ARRIVED" shows within 30 m.
  If you navigate to a contact, the target follows them. Esc, or
  View > Stop navigation, ends it.

GO TO
  Key G or the GO TO button. Type an MGRS grid (13S DD 15508 42880, with or
  without spaces, 2 to 10 digits) or lat, lon in decimal degrees
  (39.2311, -105.9789 or N39.2311 W105.9789). Optionally drop a waypoint
  there and/or navigate to it.

DRAWINGS
  DRAW > Line, Area, Box or Circle, then tap on the map:
    Line / Area: tap each point. Finish with DRAW > Finish, Enter, a double
                 tap, or (Area) tapping the first point again.
    Box:         tap two opposite corners.
    Circle:      tap the center, then a point on the edge.
  Right-click while drawing for Finish / Undo last point / Cancel; Esc
  cancels. Then name it, pick a color, optionally shade it and turn on
  geofence alerts. It is sent to everyone in ATAK's own drawing format and
  saved in SHAPES.TXT. Other users' drawings and routes show automatically.
  Right-click a drawing to delete yours (for everyone) or hide someone
  else's.

GEOFENCES
  Turn on "Geofence alerts" for any area, box or circle (when drawing it, or
  right-click it later - other users' drawings work too). TAK98 then alerts
  - sound, chat line and red banner - when anyone, you included, enters or
  leaves it. The master switch is "Geofence alerts" in Settings > Options.

MAPS
  File > Map source: USGS Topo, USGS Imagery, USGS Shaded Relief, or a plain
  grid, plus "+ Hydrography" (or View > Hydrography overlay) to lay rivers
  and lakes over any of them. Source: USGS directly over HTTPS (built-in
  TLS), a proxy URL ({layer} {z} {x} {y}), or offline cache only.
  Every tile you view is saved in TILES\ for offline use. File > Download
  map area saves the current view for a range of zoom levels (hydrography
  too when it is on). USGS serves up to zoom 16; 17-18 are enlarged.

TAK SERVER
  File > Settings: tick "TAK Server", Host and Port.
  TLS (normally 8089): tick "Use TLS", then Certificates... TAK98 needs PEM
  files; make them from your TAK .p12 files on any modern PC (usual
  password atakatak; with OpenSSL 3 add -legacy if asked):
    openssl pkcs12 -in truststore-root.p12 -nokeys -out ca.pem
    openssl pkcs12 -in user.p12 -clcerts -nokeys -out client.pem
    openssl pkcs12 -in user.p12 -nocerts -nodes -out client.key
  The key has no password, so give this laptop its own certificate that you
  can revoke, in a limited group, and keep the laptop physically secure.
  If your key file has a password (it starts with BEGIN ENCRYPTED PRIVATE
  KEY), remove it on a Windows 10/11 PC with the built-in ssh-keygen:
    copy user.key CLIENT.KEY
    ssh-keygen -p -m PEM -f CLIENT.KEY -N ""
  Plain TCP: untick "Use TLS" and use the server's stcp input (e.g. 8088).

  GET A CERTIFICATE FROM THE SERVER: File > Get certificate from server.
  Enter the server, its enrollment port (8446), your username and
  password. TAK98 makes its own key (up to a minute on a Pentium II), gets
  the certificate and saves CA.PEM, CLIENT.PEM and CLIENT.KEY next to the
  EXE (older copies become .BAK), then connects with them over TLS. The
  password is not saved. If no CA file is set yet, TAK98 trusts the server
  for this one sign-in and says so.

  CHANNELS: File > Server channels, or click "CH n/m" on the status bar.
  Tick the channels you want and click Apply; at least one must stay on.
  Needs channel selection on the server (x509useGroupCache="true" in
  CoreConfig.xml); if ATAK shows Channels on that server, it is on.
  TAK98 warns in chat when your client certificate expires within 30 days.

DATA PACKAGES
  Receive: File > Server data packages lists what is on the server
  (HTTPS 8443 with your certificate; port in Server certificates). Packages
  people send you pop up "Download and import?". Every download is checked
  against its SHA-256 and kept in PACKAGES\. TAK98 shows the markers, KML/KMZ
  overlays, drawings and iconsets inside; photos and other files stay in the
  saved .zip.
  Send: File > Send data package. Pick your markers and/or drawings and/or
  any one file (up to 16 MB), then the people to send it to and/or "Put it
  on the server too". People on the server get it through the server;
  people on the mesh download it straight from TAK98 (port 8080, PkgPort in
  TAK98.INI). Packages are not sent over the radio - too big for packet.

GATEWAY
  Settings > Options > Gateway. TAK98 then relays between its links:
    mesh <-> server: phones and laptops on the vehicle's Wi-Fi mesh and the
                     TAK Server see each other through TAK98.
    radio  -> mesh and server; chat and alerts also go out on the radio.
  By default only people, their chat, alerts, markers and drawings are
  relayed - not the server's machine feeds, which would flood the Wi-Fi.
  "All traffic" relays everything. TAK98 drops duplicates so two gateways
  cannot loop.

PACKET RADIO
  File > Radio (TNC). For a KISS TNC on a second serial port (USB-serial or
  PCMCIA serial card; COM1 stays with the GPS).
    Amateur: your callsign (with -SSID) is the AX.25 source address, which
      identifies every transmission. Nothing is ever encrypted. Keep the
      content within Part 97.
    Government: any station ID; no amateur rules applied.
    Format: Compact (short TAK98 text messages, works between TAK98
      stations, and through a TAK98 gateway onto TAK) or full CoT XML
      (several times longer, but any CoT-aware station can read it).
  Your position goes out every N seconds (default 300, 0 = never); chat,
  alerts, markers and marker deletes go out at once. Pick someone heard on
  the radio in the chat box to message them over the radio. Tick "Send KISS
  ON at start" for text-mode TNCs that need to be switched into KISS. Digi
  path (e.g. WIDE1-1) is optional. Drawings and packages are not sent over
  the radio.

MESH (NO SERVER)
  Tick "Mesh SA and chat". SA on 239.2.3.1:6969, chat on 224.10.10.1:17012,
  direct messages on TCP 4242. With several adapters, add
  McastIface=<your LAN IP> under [TAK98] in TAK98.INI.

CHAT, MARKERS, ALERTS, OVERLAYS, ICONSETS
  Chat: pick "All Chat Rooms" or a person left of the message line.
  Markers you drop (optionally with an iconset icon) go to everyone, are
  saved in MARKERS.TXT and re-sent every 5 minutes.
  Alerts: 911 button; asks before sending, repeats every 30 s until you
  cancel. Others' alerts show a flashing banner (tap to acknowledge).
  Overlays: File > Import overlay (KML, KMZ, data packages, .cot/.xml).
  Iconsets: File > Import iconset (ATAK iconset .zip).

ROUTING (Route menu, or right-click the map)
  Road directions: right-click the map > "Road directions to here", or a
    contact > "Road directions to", or Route > "Road directions to the
    selected contact". The route is drawn in blue; the arrow and the box at
    the bottom say what comes next ("In 0.3 mi: Turn left onto Main
    Street"), how far is left and about how long. Route > Show directions
    lists every turn. Leave the route for 10 seconds while moving and TAK98
    finds a new one. Arrival plays the "arrived" sound.
  Maps for the trip: Route > Download maps along the route saves the map
    tiles in a strip along the route (0.3 to 3 mi either side, the zoom
    levels you pick) for offline use, so the map is there when the signal
    is not. Do it before you leave, together with the road data.
  Online: TAK98 asks a routing server (OSRM). The default is the free public
    server router.project-osrm.org: no key, but it is a demo service for
    light use, so expect the odd "busy" answer.
  Offline: Route > Download road data saves OpenStreetMap roads in the ROADS
    folder:
      - All roads in the map area on the screen (zoom in to about 20 x 20
        miles or less), or
      - Main roads for a whole state or region (interstates, US and state
        highways), downloaded in 1-degree tiles. Type the name as it is on
        the map, e.g. Colorado. A whole state takes several minutes; it is
        quicker to do it in TAK98 on a newer PC and copy the ROADS folder.
    TAK98 joins all the files, so a route can start on your area's streets
    and continue on the state's highways. Copy ROADS between TAK98 and
    DOS TAK - the files are the same.
    Road data comes from public Overpass servers. TAK98 starts with
    overpass.private.coffee and, if that one is down or busy, tries
    overpass-api.de once (the main server is overloaded and bans programs
    that keep retrying, so TAK98 never loops). If both fail, wait and try
    again later, or pick a smaller area.
  Routing settings: Automatic (online, offline when there is no Internet),
    Online only or Offline only; the routing and map data servers (your own
    OSRM / Overpass servers work too).
  TAK routes: Route > New route (or DRAW > Route) - tap the waypoints, tap
    DRAW or press Enter, name it, Send. It goes out as an ATAK route (b-m-r)
    that ATAK and WinTAK show and can navigate. Routes from others: right-
    click the route > "Follow this route".
  Following a TAK route (or any line) uses straight legs between the
    points - for off-road driving or on foot. The arrow points at the next
    point; within 30 m TAK98 moves on to the next one.
  Route > Stop the route ends it.

ALERTS AND SOUNDS (File > Alerts and sounds, or the button in Settings)
  Each alert has its own on/off box and sound: new TAK user, chat message,
  emergency alert, geofence, arrived at the navigation point, data package
  received. Leave the file empty for the Windows sound, or pick a .WAV file
  (Test plays it). Also: repeat the emergency sound until acknowledged, and
  whether geofence alerts cover TAK users only or map items too. The
  Sounds box in Settings mutes everything.

OPTIONS (File > Settings)
  Sounds; dark theme; save all CoT to LOGS; how long stale contacts stay
  (gray); set the PC clock from the GPS (ignores GPS dates before 2024,
  which old receivers with the week-rollover bug report); geofence alerts;
  gateway.

DIAGNOSTICS
  LOGS\TAK98.LOG records start/stop, settings, server connects and errors,
  GPS fix changes, clock changes, packages, alerts, radio events and memory
  every 10 minutes. It rolls over to TAK98.OLD at 512 KB. If TAK98 crashes
  it writes the error and where it happened there and says so on screen -
  send that file in with a note of what you were doing.

TAK98.INI KEYS (besides those in the dialogs)
  PkgPort, McastIface, McastTTL, Device, ApiPort, ApiTLS, ListWidth,
  ChatHeight, Layer, Hydro, TileMode, ProxyURL, BigButtons, Night, Follow,
  TrackUp, Rings, Trails, ShowList, ShowChat, Zoom, ViewLat, ViewLon,
  Overlay1-10, Theme, ListTab, Sound0-5, Wav0-5, AlertRepeat, FenceAll,
  RouteMode, RouteServer, MapDataServer, RouteDriving,
  UID (made once - keep it).

NOT IN 2.1.1
  Photos/imagery from packages, video, editing other people's drawings,
  the full MIL-STD-2525 icon set, drawings or packages over the radio.

BUILDING (SRC folder)
  Cross-compiled with MinGW-w64 i686. Get BearSSL's source, run
  "python3 patch_bearssl_eku.py /path/to/BearSSL" (needs mono; lets TAK98
  accept a critical Extended Key Usage), then
  "sh build_bearssl.sh /path/to/BearSSL" and "make BEARSSL=/path/to/BearSSL".
  TAK98 links only to Windows 98 system DLLs, skips the C runtime start-up
  code, and uses no instructions newer than the Pentium Pro.

CREDITS
  BearSSL by Thomas Pornin (MIT license) - LICENSES\BEARSSL.TXT
  stb_image by Sean Barrett (public domain / MIT) - LICENSES\STB.TXT
  Root certificates from the Mozilla CA list (MPL 2.0) -
  LICENSES\MOZILLA-CA.TXT
  Maps: U.S. Geological Survey, The National Map (public domain).
  Road data and directions: (c) OpenStreetMap contributors, ODbL
  (openstreetmap.org/copyright); routes from OSRM (project-osrm.org).
