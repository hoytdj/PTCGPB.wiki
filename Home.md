# Pokemon TCG Pocket Bot
## Install
#### Step 1: Install AutoHotKey
- Download and install [AutoHotKey v1.x](https://www.autohotkey.com/download/ahk-install.exe)

#### Step 2: Set-Up MuMu Player
- Download and install [MuMu Player](https://www.mumuplayer.com/)
- Recommended Settings (❗**Bold** = Required)
  - CPU: 2
  - RAM: 2
  - Less resource usage
  - Forced use of discrete graphics
  - ❗**Custom: 540 x 960 220 dpi**
  - ❗**Screen brightness: 50**
  - ❗**Screen style: Common**
  - FPS: 60
  - ❗**Do not turn on the FPS display**
  - Close system sound
  - ❗**Uncheck: Keep running in the background**
  - ❗**Check: Enable Root Permissions**
  - Exit directly
- Clone and then name your instances "1", "2", "3", "4", etc. without the quotes. NOTHING ELSE! JUST THE NUMBER!
  - You can clone them after doing step 3.
  - Make sure there are no other instances named the same even if they aren't running!
- The very first instance in the multi-instance window is incompatible. just name another one 1.

#### Step 3: Install PTCGP
- Download the [PTCGP Speed Mod](https://modsfire.com/2oAXR5nMv051Q6W)
- Drag and drop into your MuMu instance
- Do not move the app from where it is placed on the home screen.
- Manually open the game.
- Click the "PM" logo in top left > cog wheel > save preferences > cog wheel > minimize
- Go through the game until it finishes downloading the initial ~600 mb download

#### Step 4: Windows settings
- ❗**Change scale to 125% or 100% in your windows settings.** Press windows key > Type "display settings" > Look for the scale setting and change it to 100% or 125% for all of your monitors.
- All Windows color filters off
- HDR off

#### Step 5: Download the PTCGP Bot
- Download the [PTCGP Bot Latest Release](https://github.com/hoytdj/PTCGPB/releases/latest) zip.
- Extract it by right clicking the zip > extract.

#### Step 6: Start the Bot
- Run `PTCGPB.ahk`
- See [Bot Setup](#bot-setup) for detailed configuration options
- Press "START BOT" when ready.
- ❗**Allow adb to run and through the firewall if it asks you**
- ❗**On first run after pressing start you will be prompted for super user access in each instance. Select to allow forever.** If you are not prompted make sure you have root settings enabled then try again.

## Bot Setup
<a href="https://github.com/user-attachments/assets/41d8fa58-ada4-4cee-8313-fa745d2c887f" target="_blank">
  <img src="https://github.com/user-attachments/assets/41d8fa58-ada4-4cee-8313-fa745d2c887f" width="400"/>
</a>

#### 1) Friend ID
Enter the Friend ID (a.k.a. Friend Code) for your main account. This setting is typically used when _not_ rolling in a group.
Alternatively, you can list Friend Codes for any main accounts you want to add in `ids.txt`. If you are using `ids.txt`, you can leave this field blank.

#### 2) Instance Settings
- **Instances** - Number of MuMu rolling instances you are running.
- **Columns** - Number of columns when tiling instances on the screen.
- **Start Delay (sec)** - Delay (in seconds) between launching each AHK bot script for each instance. This can be useful to help stagger resources and friend invites.
- **Run Main(s)** (checkbox/field) - Check this box to run the bot for your Main instance. This will accept friend requests from rolling instances. If you are running more than one Main (i.e., alt accounts), enter the total number in the field.

#### 3) Time Settings
- **Action Delay (ms)** - Standard delay (in milliseconds) between bot actions. For slower systems or connections, you may need to increase this number. For particularly fast systems, you may want to decrease this number.
- **Swipe Speed (ms)** - Time (in milliseconds) to execute the pack opening swipe. Again, depending on the speed of the system you may need to tune this number. If it regularly requires more than one swipe to open a pack, try adjusting this setting.
- **Wait Time (sec)** - Time (in seconds) the bot will wait after setting all friend requests. This gives main instances time to accept the request(s).
- **Base Game Compatibility** (checkbox) - When unchecked (default), the bot will attempt to run the PTCGP game at 3x speed. When checked, the bot assume you are using the base game without a speed mod.

#### 4) System Settings
- **Monitor** (Resolution selector)
- **Scale**
- **Folder Path**
- **OCR** and **Client** language
- **Launch All Mumu Delay**
- **Auto Launch Monitor** (checkbox)

These settings control how the bot interacts with your system and emulator.

#### 5) God Pack Settings
- **Min. 2 Stars**
- **2\* for SR**
- **Method** (dropdown: 1 Pack / 3 Pack / etc.)
- **1 Pack Method** (checkbox)
- **Menu Delete Account** (checkbox)

Settings for optimizing god pack hunting and account cycling.

#### 6) Pack Selection
- **Shining**, **Arceus**, **Palkia**, **Dialga**
- **Pikachu**, **Charizard**, **Mewtwo**, **Mew**

Choose which packs to open based on availability or goals.

#### 7) Card Detection
- **Single Full Art**, **Single Rainbow**, **Single Trainer**
- **Double 2 Star**
- **Only for Shining Booster** (checkbox)
- **Ignore Invalid Packs** (checkbox)
- **Save Crowns**, **Save Shiny**, **Save Immersives**

Configure how the bot evaluates pulls and what it saves.

#### 8) Discord Settings
- **Discord ID**
- **Webhook URL**
- **Send Account XML** (checkbox)

Use this section to link the bot with your Discord for updates or results

#### 9) Heartbeat Settings
- **Discord Heartbeat** (checkbox)
- **Name**
- **Webhook URL**
- **Heartbeat Delay (min)**

Periodically sends pings to Discord to show the bot is active.

#### 10) Download Settings
- **ids.txt API**
- **vip_ids.txt (GP Test Mode) API**

Used to pull or sync external ID lists or test data.
