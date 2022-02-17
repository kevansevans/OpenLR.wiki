The LRPK format is a specially designed binary save type for Line Rider that focuses on being version agnostic, feature agnostic, and has the added bonus of being the smallest save format yet. While it is not as flexible as using JSON, it's designed in such a way that adding extra data to the save is easy as can be.

This style of data is borrowed from how id Software's Doom stored it's data in what's known as a wad file. By using a directory table of pointers, the format can quickly and easily add new data to the save without having to majorly rework how info is being read.

To help compress the format, the LRPK takes a few liberties to ensure it takes as little space as possible, such as isolating non-critical info to separate data chunks, and culling unnecessary info for specific data types.

***
# Header

* **0x00:** Magic number 4C 52 50 4B, read as a string spelling out LRPK
* **0x04:** Unsigned 32 bit unsigned integer denoting number of directories
* **0x08:** 32 bit unsigned integer to directory pointers with header size added.

Header size is currently 12 bytes.

***
# Directory list

From the offset grabbed from 0x08, you'll find the directory list. These data entries are nothing more than pairs of info to instruct the loader where and how to read the data.

For N specified times as read in the the header (0x04 to 0x07):
* **0x00:** 8 character UTF-8 string denoting the data type, hereby as 'Lumps' from now on.
* **0x08:** Offset pointer to the data within the file. Header size (12) will need to be added.
***
# Currently supported lumps:
* VERSINFO
* TRACKDEF
* LINEDEF
* LINEDECO
* RIDERDEF

Lumps that are fewer than 8 characters must be padded with spaces, no null terminator.

***
## VERSINFO

VERSINFO, aka Version info, should be the very first lump to be found and read. The data in here helps notify the engine if it contains data that is unsupported, or came from a special build that added nonstandard data. It is recommended that source port devs only send an alert to the user that there are potentially unsupported features within the save, and that they may experience a less than ideal track playback experience.

* **0x00:** In-dev save, for when tracks are made with experimental features not yet finalized. Read as a Bool. Recommended to ignore every other flag in this lump if true, and highly encouraged to notify the user.
* **0x01:** Engine version, to denote what source port the save was made in. Reserved values:
   * 0: OpenLR
   * 1: Line Rider Advanced
   * 2: Linerider.com
* **0x02:** Library version, to denote which version of HXLR this was made under. This value will change with updates to HXLR when more lump types are added and supported.
* **0x03:** Save revision, in the event that this format needs to change, justifying the need to read it differently. Ideally this number should never be any other value aside from 1, unless a critical bug is found, or needed improvement is provided. Adding newer lump types does not increase this number.
* **0x04:** Source port revision. If engine matches, this acts as a second number to notify the user if the save is too new for the current build.

***
Here on, lumps may be read/written in any order. LINEDEF and RIDERDEF are 'critical' lumps. These lumps explicitly store data that is necessary for a track to work under "6.2" conditions and require the most exact data. Special lumps, such as TRACKDEF, LINEDECO, LINESPEC (TBA), RIDERMOD (TBA), and RIDERMOD (TBA), contain a mix of critical and non-critical data to the track. Post 6.2 features, aka red line multipliers or scenery thickness, will be stored in special lumps.

***
## LINEDEF

LINEDEF is the lump denoting all physics line types. Blue, Red, Slowdown, and even trap door if supported.

* **0x00:** 32 bit unsigned integer (N) denoting the number of physics enabled lines to read

For N times:
* **0x00:** 32 bit unsigned integer, Line ID for data redundancy.
* **0x04:** X position of the start, Double precision float (8 Bytes)
* **0x0C:** Y position of the start, Double precision float (8 Bytes)
* **0x14:** X position of the end, Double precision float (8 Bytes)
* **0x1C:** Y position of the end, Double precision float (8 Bytes)
* **0x24:** 1 byte denoting line type
* **0x25:** 1 byte denoting flipped, read as bool
* **0x26:** 1 byte denoting LIM type, AKA Anti-gravity well type

## LINEDECO

LINEDECO is the lump denoting specifically scenery lines. Since these do not affect the physics sim, we can cull a lot of info from them. We do not need to store things such as their type, if they're flipped, or even if they have a lim type. (Why would they have anti-gravity wells to begin with?) 

* **0x00:** 32 bit unsigned integer (N) denoting the number of scenery lines to read

For N times:
* **0x00:** 32 bit unsigned integer, Line ID for data redundancy.
* **0x04:** X position of the start, Single precision float
* **0x08:** Y position of the start, Single precision float
* **0x0C:** X position of the end, Single precision float
* **0x10:** Y position of the end, Single precision float

Scenery lines do not need to maintain double precision, as by the time the imprecisions are noticeable, the user is already far off into the billions on the canvas. Since line positions are interpreted as pixel positions (at a scale of 1 of course), 0.01 is a hundredth of a pixel, meaning you'd have to be extremely zoomed in to see a hint of that being wonky, let alone anything smaller.

## RIDERDEF

RIDERDEF contains info on Rider position only. For each RIDERDEF lump found, add a new rider.

* **0x00:** X position of the rider start, Double precision float (8 Bytes)
* **0x08:** Y position of the rider start, Double precision float (8 Bytes)

## TRACKDEF

Trackdef contains info on the track's properties. Take careful notice of the starts of these offsets, as they are not static.

* **0x00:** 1 Byte length denoting string length track name (T)
* **0x01:** UTF-8 String in T length denoting track name
* **From the end of T:** 1 Byte denoting length of author name (N)
* **End of T + 1:** UTF-8 String in N length denoting author name
* **End of N:** 1 Byte denoting grid model.
   * 0: 6.0 Grid Physics
   * 1: 6.1 Grid Physics
   * 2: 6.2 Grid Physics (Default)
   * 3 or higher: Non-standard physics that are currently undefined.
 

# In-Dev lumps and plans

* LINESPEC. Due to the nature of various engines supporting a wide variety of features and niche things, this lump will be reserved for lines that have non-standard data in it (Post 6.2). The format is planned as such:
   * **0x00:** 32 bit unsigned integer, denoting which line is to be set with special data
   * **0x04:** 32 bit unsigned integer denoting JSON string length (S)
   * **0x05:** JSON string at S length containing custom data.
   * Due to the arbitrary nature of these special fields, support for LINESPEC will be left up to the developer. However, in order to maintain saves work across each version, this lump must not be discarded. The ensures that saves work between different revisions (assuming missing features aren't critical), and saves work between source ports.
* FLAGDEF. Contains info on flags, enables easy resuming of projects. No planned outline yet.
* RIDERMOD. Contains special data in the same way LINESPEC does. No planned outline yet.
* STRTRACK/ENDTRACK. Empty data, used to mark the beginning and end of a track, akin to how .sols worked.
* LAYERDEF. Support for Linerider.com's layer feature. No planned outline yet.
