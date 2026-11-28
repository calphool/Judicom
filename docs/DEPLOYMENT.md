# Judicom Deployment

How the working system is set up, and how to rebuild it.  The configuration files are in [`deploy/`](../deploy); passwords and family
phone numbers are **not** in git (the repository is public), so each place that needs one says where it comes from.

```text
Judi's phone number (VoIP.ms DID) --SIP--> NAS: Asterisk in Docker --Tailscale--> Judicom: baresip + judicom-phone
                                           screens callers against                  rings, shows the caller's name,
                                           judicom-allowed.conf                     dials the buttons
                                                    ^ every 10 min                          ^ every 10 min
                                           NAS: ~/judicom/contacts.txt  <-- the ONE caller list (edit only this)
                                           NAS: /mnt/8tbdrive/Photos/Judi  --every hour-->  Judicom: ~/photos
```

| Part | Where it runs | Kept in git | Kept only on the device |
|---|---|---|---|
| VoIP.ms account, DID, caller ID | voip.ms web portal | the settings, below | everything |
| Judi's caller list (master) | NAS: `/home/pi/judicom/contacts.txt` | `deploy/nas/judicom/` (the script) | the list itself |
| Family photos (master) | NAS: `/mnt/8tbdrive/Photos/Judi` (shared with Jellyfin) | | the photos and `.meta` captions |
| Asterisk (PBX) | NAS `naspi`, Docker container `asterisk` | `deploy/nas/asterisk/` | passwords, the two messages |
| baresip (phone line) | Judicom, service `judicom-baresip` | `deploy/judicom/` | `~/.baresip/accounts` (password) |
| The phone program | Judicom, service `judicom-phone` | `software/` | `~/contacts.txt`, `~/photos/` |

## 1. VoIP.ms (web portal)

- **Sub-account** `<account>_asterisk`: the account Asterisk registers with (server **chicago4**).
  CallerID: **Use one of my DIDs** -> Judi's number.  ("Passing its own CallerID" does not work: Asterisk sends none, and VoIP.ms
  answers every outgoing call with `503 Service Unavailable`.)
- **DID** (Judi's number, a local number where she lives): routing **SIP/IAX -> the `_asterisk` sub-account**, POP **chicago4**.
- VoIP.ms gives up on an unanswered incoming call after about **60 s** and delivers it again.  That is why the Judicom rings for
  only 40 s (`Dial(PJSIP/judicom,40)` in `judicom-inbound.conf`): Asterisk must play "Judi can't come to the phone" before that.

## 2. The NAS: Asterisk

Asterisk 22 runs in Docker (`deploy/nas/asterisk/compose.yaml`, image `andrius/asterisk` pinned to one exact build of 22.11.0,
host networking).  Its config folder is `/home/pi/asterisk/config` on the NAS, mounted as `/etc/asterisk`.  **The NAS also runs Jellyfin**: change only this folder and
reload Asterisk's pieces; never restart Docker or the NAS for a phone change.

| File | What it does |
|---|---|
| `pjsip.conf` | two transports: home network (VoIP.ms) and Tailscale (the Judicom), both port 5060; put the NAS's two addresses in place of `NAS_HOME_ADDRESS` and `NAS_TAILSCALE_ADDRESS`; includes the next two |
| `voipms.conf` | the VoIP.ms registration and endpoint; incoming calls land in context `from-voipms`.  From `voipms.conf.example`.  A refused login is tried again every 15 minutes (`fatal_retry_interval=900`): without it, one `401` from VoIP.ms (2026-11-11, a glitch on their side) stopped the registration for good, until it was re-registered by hand (`pjsip send register voipms-registration`) |
| `judicom.conf` | the Judicom's account (endpoint `judicom`, Tailscale only); its calls land in `from-judicom`.  From `judicom.conf.example` |
| `voipms-dialplan.conf` | `from-judicom`: test numbers 100 (melody) and 101 (records 5 s and plays it back), and 10-digit North American numbers out through VoIP.ms (nothing else can be dialled out).  `from-voipms`: hands every call to `judicom-inbound` |
| `judicom-inbound.conf` | screening: caller on the allowed list -> the Judicom rings 40 s, then "can't come to the phone" (also when busy); anyone else, or a hidden number -> the protected-number message |
| `judicom-allowed.conf` | the allowed callers, 10 digits each.  **Written by `apply_contacts.py`** from the caller list (below): do not edit it |

**Leave the NAT settings in `voipms.conf` alone** unless you test after: `expiration=120` (the registration is renewed every
couple of minutes), `qualify_frequency=60`, and on the endpoint `rtp_symmetric`, `force_rport`, `rewrite_contact` and
`rtp_keepalive=1`.  They came out of getting the voice to work both ways through the home router (one side of the conversation
went missing before); which of them did it was not recorded.  After changing any of them, make test calls both ways and talk
from both ends, including an incoming call after the line has been idle for more than 10 minutes.

`extensions.conf` is Asterisk's stock file with these lines at the end (the first was there already):

    #include "voipms-dialplan.conf"
    #include "judicom-inbound.conf"
    #include "judicom-allowed.conf"

The two messages are `custom/judicom-protected.wav` and `custom/judicom-unavailable.wav`: the files
`/home/pi/asterisk/sounds-custom/judicom-*.wav` on the NAS, which the container sees as `/var/lib/asterisk/sounds/custom/`.
Make them with `deploy/prompts/make_prompts.sh <contact number>` (Piper text-to-speech; the wording is in `protected.txt` /
`unavailable.txt`) and copy them into that folder (the script says how).  Asterisk's logs, with the call history, are in
`/home/pi/asterisk/log/` the same way.

### Upgrading Asterisk

`compose.yaml` names one exact image (tag and digest), so Asterisk changes only when that line is changed.  To upgrade, at a
quiet time (calls drop while the container is replaced):

1. Choose a build on Docker Hub (`andrius/asterisk`, tags like `22.11.0_debian-trixie-<build>`) and note its digest.
2. On the NAS, keep the old line, change the `image:` line in `/home/pi/asterisk/compose.yaml`, then
   `cd ~/asterisk && docker compose up -d` (this replaces only the Asterisk container; config, messages and logs are in the
   mounted folders).
3. Check: `docker exec asterisk asterisk -rx "pjsip show registrations"` shows VoIP.ms `Registered`, `pjsip show contacts` shows
   the Judicom `Avail`, and a test call both ways works.  If not, put the old line back and `docker compose up -d` again.
4. Commit the same change to `deploy/nas/asterisk/compose.yaml` in the repository.

### The housekeeping website

**https://naspi.local:8080** at home, **https://naspi-1:8080** over Tailscale (e.g. from a phone away from home).  Pages:
**Callers** (who may ring Judi, names, the two buttons; applied to Asterisk at once), **Events**, **Caller pictures** (any picture,
cropped square from the middle and made 800 x 800 PNG, named after the caller), **Photos** (the slideshow: upload with a
caption, edit captions, remove) and **Features** (which parts of the Judicom are on).  It edits exactly the files described below,
so editing them by hand still works too.

- It speaks HTTPS with a self-signed certificate (`deploy/nas/admin/make_cert.sh`; the key stays in `/home/pi/judicom/tls`), so each
  browser warns once.  Plain `http://` no longer works on this port.
- Every page needs signing in as `pi` with pi's password on the NAS (checked by PAM; no copy is kept).  A sign-in lasts 12 hours or
  until the website restarts, and 5 wrong tries from one address lock it out for 5 minutes.  Needs `python3-pampy`; without it nobody
  can sign in.
- It only answers the home network, Tailscale and the NAS itself, only under the NAS's own names and addresses, and every change
  needs the page's own form token, so a web page elsewhere cannot change the caller list.
- A list with a mistake in it (a number without its area code, two people on one button, a date it cannot read) is shown with the
  problem and not saved.  Each saved list's previous version is kept in `/home/pi/judicom/history/` (newest 30 each).
- Removed pictures are moved to `/mnt/8tbdrive/.judicom-deleted/` (`caller pictures/`, `photos/`), not erased.
- Uploaded photos bigger than 3000 pixels are shrunk (and turned upright); others are stored as they came.
- **Features** turns parts of the Judicom on or off: **Calm mode** (off until turned on: for a restless day, only the
  night clock's screen, day and night, with nothing coming round; calls in and out and messages from the website work as
  usual, and messages still wait for the morning at night; the home page says when it is on), upcoming events (the info screen: the day, date and time over the events
  coming up), Bible verses, the weather, jokes,
  the night clock (off: the photos all night), the hidden games (off: the hidden menu has only the shell), and **Call by touch**
  (off until turned on: with the handset up, a touch button for everyone in the caller list, with a round picture or their
  initials, and no arrows; a touch calls them as a button would, and the two real buttons call nobody.  Holding both for the
  hidden menu, the games, and clearing a message still work).  The photos (except in calm mode) and the
  phone are always on.  It also sets the night hours (9 PM to 6 AM unless changed): the night clock shows then, and messages
  wait for the morning then even with the night clock off.  Saved in `/home/pi/judicom/features.txt` (`info = on`,
  `jokes = off` ..., `night_from = 21:00`, `night_to = 06:00`; a part not named, or no file, is on) and handed to the Judicom at once with the "See Judicom Now" key (`tools/nas_request.py features`); the Judicom also fetches
  it every 10 minutes, so a change made while it was off still arrives.  Its copy: `/home/joe/features.txt`.
  Each part has a little picture of how it looks, drawn on the NAS by the Judicom's own drawing code from the NAS's lists
  (`python3 -m judicom.previews`, in its own process, again every 5 minutes or when a list changes; kept in
  `/home/pi/judicom/web-cache/previews/`; the weather one is an example).
- Code: `deploy/nas/admin/judicom_admin.py` (Flask + Pillow, both from Debian), run from a clone of this repository at
  `/home/pi/Judicom` by `judicom-admin.service` (as pi; `Nice=10`, `MemoryMax=400M` to stay out of Jellyfin's way).
  Install: `git clone https://github.com/calphool/Judicom.git ~/Judicom && bash ~/Judicom/deploy/nas/admin/install_admin.sh`.
  Update: `cd ~/Judicom && git pull && sudo systemctl restart judicom-admin`.  Log: `journalctl -u judicom-admin`.

**See Judicom Now** shows what the Judicom's screen is showing, looked at again every 10 seconds while the page is in view (it
stops when the tab is hidden, so an idle page costs the Judicom nothing). It also sends Judi a message: a speech bubble with the
face of someone in the caller list and three beeps on the ringer speaker, until she touches the screen, presses a button or lifts
the handset (`software/judicom/messages.py`; calls come first, and at night it waits for the morning). The page shows when she has
read it. Messages wait in `/home/joe/messages/` and read ones go to `read/` there. The NAS asks over Tailscale with its own key,
which can only run `software/tools/nas_request.py` (the picture, a message, and which messages have been read):

- On the NAS: `ssh-keygen -t ed25519 -N "" -C judicom-screen -f ~/.ssh/judicom_screen`, then
  `ssh-keyscan -t ed25519 judicom >> ~/.ssh/known_hosts`.
- On the Judicom, in `/home/joe/.ssh/authorized_keys`:
  `restrict,command="/usr/bin/nice -n 10 /usr/bin/python3 /home/joe/Judicom/software/tools/nas_request.py" ssh-ed25519 AAAA... judicom-screen`
- On the Judicom, reading the screen needs root, so a copy of `screen_grab.py` that only root can change goes in
  `/usr/local/lib/judicom/`, and sudo may run that copy and nothing else of it (never the one in the repo, which `joe` can edit).
  After changing `screen_grab.py`: `sudo install -m 755 software/tools/screen_grab.py /usr/local/lib/judicom/`.

### Judi's caller list

`/home/pi/judicom/contacts.txt` on the NAS is the only list to edit: same format as `software/contacts.example.txt`
(`number | name | relationship | button`).  Everyone in it may ring the Judicom; `left` / `right` put a person on a button.

- `/home/pi/judicom/apply_contacts.py` writes `judicom-allowed.conf` from it and reloads the dialplan, only when something
  changed.  It is a **link** into the NAS's copy of the repository
  (`ln -sf /home/pi/Judicom/deploy/nas/judicom/apply_contacts.py /home/pi/judicom/apply_contacts.py`), because it reads the list
  with `software/judicom/callers.py` from there: the same reading as the Judicom's and the website's.  A `git pull` in
  `/home/pi/Judicom` updates it.  `pi`'s crontab runs it every 10 minutes:
  `*/10 * * * * /usr/bin/python3 /home/pi/judicom/apply_contacts.py >/dev/null 2>&1`.  Run it by hand for an instant update;
  `--dry-run` shows what it would write.  Its log: `/home/pi/judicom/apply.log`.  The list before each change is kept as
  `judicom-allowed.conf.prev`.
- A list that cannot be read or has nobody in it changes nothing (the last good allowed list stays, and the log says why).
- The Judicom fetches the same file itself every 10 minutes (section 3), with its own key.  That key's line in
  `/home/pi/.ssh/authorized_keys` only lets it read this list and the events list (below):
  `restrict,command="/home/pi/judicom/serve_list.sh" ssh-ed25519 AAAA... judicom-contacts-sync`
  (`serve_list.sh`, from `deploy/nas/judicom/`, answers `contacts`, the default, `events`, `verses`, `jokes`, `features`,
  `people-list` or `people`, and refuses anything else).

### Pictures of the people

`/home/pi/judicom/people/` on the NAS: one picture per person in the caller list, named as in the list (`Frank.png`, `Ann.jpg`,
`Aunt Sue.jpg`; capitals do not matter).  The Judicom shows it in place of the handset while calling that person, talking with
them, or when they ring.  **Square, 800 x 800 pixels, head and shoulders filling most of it** (a profile picture is ideal); at least
400 x 400; .png, .jpg or .jpeg; under 5 MB.  A picture that is not square is cropped from the middle.  No picture: the handset, as
before.  The Judicom checks the folder with the caller list (every 10 minutes) and copies only what changed; removing a picture
here removes it there.  Not in the Jellyfin photo folder: the faces would turn up in the slideshow.

### Judi's events

`/home/pi/judicom/events.txt` on the NAS (start from `deploy/nas/judicom/events.example.txt`): birthdays, holidays and visits for
the Judicom's info screen, which shows the next five (fewer when long names leave no room) with a countdown ("Christmas, December 25 (52 days to go)").  One per line:
`12-25 | Christmas` (every year), `4th Thursday of November | Thanksgiving` / `last Monday of May | Memorial Day` /
`Easter | Easter`, `4th Sunday before 12-25 | Advent`, `46 days before Easter | Ash Wednesday`, `Pentecost | Pentecost` (every year, moving; the church year's moving days also work by name, see `FEASTS` in `software/judicom/events.py`), or `2026-11-08 10:30 | Visit from Ann` (once; the time is optional).  It starts with the US
federal holidays and the common family ones (Easter, Mother's Day, Father's Day, Halloween, ...): delete any that are not wanted.  The Judicom fetches it with
the caller list every 10 minutes; format details at the top of `software/judicom/events.py`.
Each event on the screen gets a little cartoon chosen from words in its name (`software/judicom/event_icons.py`), and every holiday
on the list has its own: New Year's Eve -> clock at midnight, New Year's Day -> party hat, Martin Luther King Jr. -> dove,
Valentine -> heart, Presidents -> stovepipe hat, St. Patrick -> shamrock, Easter -> egg, Mother -> flower, Memorial -> poppy,
Flag -> flag, Juneteenth -> star, Father -> tie, Independence / 4th of July -> fireworks, Labor -> hammer and wrench,
Grandparents -> rocking chair, Columbus -> ship, Halloween -> pumpkin, All Saints -> candle, Veterans -> medal,
Thanksgiving -> turkey, Christmas Eve -> stocking, Christmas -> tree, Ugly Sweater -> sweater.  The family's own made-up days (Morse Code, Dog Biscuit, No Pants, ...) each have one too: the list is at the top of `event_icons.py`.  Any birthday -> cake, anniversary / wedding -> two rings,
Visit -> house; anything else a calendar page with the day on it.

### Judi's photos

`/mnt/8tbdrive/Photos/Judi` (on the 8 TB drive, shared with Jellyfin; owner `pi`, group `media`) is the master photo folder: each
picture with its `.meta` caption file (format: top of `software/judicom/photos.py`), no subfolders.  Add, change or remove pictures
there; the Judicom copies the folder every hour (section 3).  The Judicom's key can only **read** it: its line in
`/home/pi/.ssh/authorized_keys` is
`restrict,command="/usr/bin/rrsync -ro /mnt/8tbdrive/Photos/Judi" ssh-ed25519 AAAA... judicom-photo-sync`
(`rrsync` comes with rsync; `-ro`: nothing can be written or removed on the NAS through it).

**How photos get there: the mail importer.**  Family members email pictures to the family uploads Gmail address.  Every 5 minutes
the `jellyfin-mail-importer` timer (system unit, runs as `pi`) runs `/home/pi/jellyfin-mail-importer/import_photos.py`
(copy: `deploy/nas/jellyfin-mail-importer/`; its Gmail app password and Jellyfin key are in `config.env` there, not in git).  It
reads the unread emails, picks the photo folder whose name best matches the **subject** (fuzzy match; "For Judi" -> `Judi`;
no good match -> the fallback folder), saves the picture and video attachments there, deletes the email and asks Jellyfin to rescan.
For Judi's folder it also turns caption lines in the email's text into a `.meta` file next to each picture:

    people: Ann and Joe
    relationship: Your daughter and son-in-law
    taken: 2025-12-24

(Also accepted: names / who, relation, date / when; any capitals.  Only the sender's own text counts, not a quoted reply, a forwarded
message or a signature.  `CAPTION_FOLDERS` in `config.env` lists the folders that get captions; default `Judi`.)  The words are
saved as typed; the Judicom tidies them on the screen however they were written ("bryson and JOE" -> "Bryson and Joe",
"great-grandson" -> "Your great-grandson", "10/24/2026" -> "October 24, 2026"; rules at the top of `software/judicom/photos.py`).  The Judicom shows
.jpg, .png and .bmp only: an iPhone `.heic` is saved (and Jellyfin shows it) but not on the Judicom.
Log: `journalctl -u jellyfin-mail-importer`.

### Judi's verses

`/home/pi/judicom/verses.txt` on the NAS (start from `deploy/nas/judicom/verses.example.txt`: 50 comforting KJV verses, their
words taken from a public-domain KJV text): `reference | words`, one per line, `[2]` where verse 2 begins inside a passage.  The
Judicom fetches it with the caller list every 10 minutes and shows one verse, on a page that looks like an old Bible, when its
turn comes in the rotation after the photos (info, verse, weather, joke: so after every 20 photos), for 30 seconds; every verse
once before any comes again.

### Judi's jokes

`/home/pi/judicom/jokes.txt` on the NAS (start from `deploy/nas/judicom/jokes.example.txt`: about 100 gentle dad jokes):
`setup | punchline`, one per line.  The Judicom fetches it with the caller list every 10 minutes and shows one after the weather
screen in the rotation (info, verse, weather, joke): the setup in big letters with a jester at the bottom, the punchline appearing
under it 8 seconds later, 30 seconds in all; every joke once before any comes again.  Without the file the joke screen is skipped.
The list leaves out jokes about forgetting, getting old, doctors and hospitals, death, weight and diets, and money;
`software/tests/test_jokes.py` checks the example list for those words, its length and repeats.

### The offline alert

`/home/pi/judicom/watch_judicom.py` (from `deploy/nas/judicom/`; `pi`'s crontab, every 5 minutes) checks that the Judicom is
registered with Asterisk, that Asterisk answers, and that Asterisk is registered with VoIP.ms (`pjsip show registrations`:
without it, calls to Judi's number never reach the NAS).  It emails when one of them has been wrong for 30 minutes ("Judicom
offline", or "Judi's phone line down" when only the VoIP.ms line is), then once a day at about 9 am while it stays that way, and
once when it is back (with how long it was gone).  Short blips send nothing.
- Settings: `/home/pi/judicom/watch.env` (not in git): `ALERT_TO=` (who gets it), `DELAY_MINUTES=30`, `REMINDER_HOUR=9`
  (empty: no daily reminders), and optionally `PING_URL=` (below).
- **When the NAS itself is off, hung, or the home internet is down, the watcher cannot email anyone.**  For that it fetches
  `PING_URL` on every run: make a free check at [healthchecks.io](https://healthchecks.io) (period 5 minutes, grace 30 minutes,
  your email), and put its ping URL in `watch.env`.  When the pings stop, healthchecks.io emails you.  The URL is private (anyone
  with it could fake the pings); a failed ping is logged once, not every 5 minutes.
- Sent through the mail importer's Gmail account (its `config.env`; read, not copied).
- `python3 ~/judicom/watch_judicom.py --status` (what it sees now), `--test` (send a test email); log `~/judicom/watch.log`.
- It cannot tell when only the phone program on the Judicom has crashed while baresip still runs (systemd restarts it anyway).

On the Judicom itself: while baresip is not running or not registered with the PBX (no network, Tailscale down, NAS or Asterisk
down), a button does not dial; the screen says "The phone is not working.  It is being fixed." for 15 seconds (`OUT_OF_ORDER_SECONDS`).  baresip notices a lost PBX at its next registration, within about 1.5
minutes (`regint=60` plus the 32 s SIP timeout); a call tried before that may still end in "No answer.".
Callers meanwhile hear the "not available" message from the PBX.  It is back to normal by itself once baresip registers again.

### The NAS's weekly backup

`deploy/nas/backup/` (install on the NAS: `bash install_backup.sh`): root's `naspi-backup.timer`, **Sundays 06:00**, after the
NAS's own `backup-sd-image` (04:00, about an hour).  It covers what the NAS's other backups miss: `/home/pi` lives on the SSD,
which nothing else copies, and the NAS's SD-card image is written to that same SSD.  Everything goes to `/mnt/2tbdrive`, and the
existing `rsync-backup` mirror (every 8 hours) copies it to `/mnt/2tbdrive2`.
- `naspi-snapshots/<date>/`: `/home/pi` without the caches (`.cache .npm .nuget .nvm`): the Judicom's lists and pictures,
  the Asterisk configs and passwords, the mail importer's settings, `watch.env`.  Unchanged files are hard links to the week
  before, so a snapshot costs only what changed (about 1 GB for the first).  The newest **8** are kept.  To get a file back:
  copy it out of the snapshot of the week you want.
- `naspi-sd-images/naspi-sd-<date>.img.zst`: the NAS's SD-card image, compressed and checked (`zstd -t`).  The newest **2**.
  Restore: `zstd -dc naspi-sd-....img.zst | sudo dd of=/dev/sdX bs=4M conv=fsync` onto a card of at least 128 GB.
- **Space:** nothing is written while the drive has less than 10 % free; the oldest snapshots are removed first to make room,
  and if that is not enough the run fails (and says so).
- Settings: `/etc/naspi-backup.env` (root only, not in git; `naspi-backup.env.example`): `PING_URL=` of a healthchecks.io check
  (period 7 days, grace 1 day), which emails when a run fails or does not happen; the `KEEP_...` counts and `MIN_FREE_PCT`.
- Run now: `sudo systemctl start naspi-backup`; log: `journalctl -u naspi-backup`.

### Call history

Asterisk writes one line per call (and per leg of a call) to `/var/log/asterisk/cdr-csv/Master.csv` in the container, which is
`/home/pi/asterisk/log/cdr-csv/Master.csv` on the NAS (a folder mounted by `compose.yaml`, so it survives a new container and is in
the weekly backup): who called whom, when, how long it rang and was talked, and how it ended (`ANSWERED`,
`NO ANSWER`, `BUSY`, ...).  Times are **UTC** (the container's clock; US Central time is 6 hours behind, 5 in summer).  It holds phone
numbers: it stays on the NAS.  The `cdr-csv` folder must exist (without it every call logs a harmless
"Unable to open file ... Master.csv" error):

    tail -20 /home/pi/asterisk/log/cdr-csv/Master.csv
    # if the folder is ever missing:  docker exec asterisk sh -c "mkdir -p /var/log/asterisk/cdr-csv && chown asterisk:asterisk /var/log/asterisk/cdr-csv"

### Applying a change (safe: no restart, no dropped registrations)

Back up the file first (`cp -p x.conf x.conf.before-<what>-<date>`), edit, then:

    docker exec asterisk asterisk -rx "dialplan reload"        # extensions*.conf, voipms-dialplan.conf, judicom-*.conf
    docker exec asterisk asterisk -rx "module reload res_pjsip.so"   # only for pjsip.conf / voipms.conf / judicom.conf

### Checks

    docker exec asterisk asterisk -rx "pjsip show registrations"   # voipms ... Registered
    docker exec asterisk asterisk -rx "pjsip show contacts"        # judicom/sip:...@(its Tailscale address) = the Judicom is registered
    docker exec asterisk asterisk -rx "dialplan show judicom-allowed"
    docker exec asterisk asterisk -rx "core show channels"         # calls up right now

A call from Asterisk to the Judicom, for testing (rings it as "unknown caller"; lift the handset and the melody plays):

    docker exec asterisk asterisk -rx "channel originate PJSIP/judicom extension 100@from-judicom"

To see why a call failed, turn on detailed logging for one call, then off again:

    A="docker exec asterisk asterisk -rx"
    $A "logger add channel /var/log/asterisk/judicom-debug.log notice,warning,error,verbose"; $A "core set verbose 3"
    $A "pjsip set logger host 208.100.60.6"                 # SIP messages to and from VoIP.ms
    # ... make the call, then read:  docker exec asterisk cat /var/log/asterisk/judicom-debug.log
    $A "pjsip set logger off"; $A "core set verbose 0"; $A "logger remove channel /var/log/asterisk/judicom-debug.log"

(The log holds the VoIP.ms account name and login exchanges: delete it afterwards.)

### Firewall

One hand-made rule guards Asterisk; everything else in the NAS's nftables ruleset is made automatically by Tailscale (the
`ts-...` chains) and Docker (the `DOCKER...` chains).  Debian's own `nftables` service is **off** and `/etc/nftables.conf` is the
untouched default; the rule has its own service instead:

| File on the NAS | Copy | What it does |
|---|---|---|
| `/etc/asterisk-firewall.nft` | `deploy/nas/firewall/` (as it was before the set) | table `inet asterisk_test`: on the home network (`eth0`), SIP (UDP 5060) from anyone not in the set `voipms` (VoIP.ms's Chicago server) is **dropped**.  Written by `voipms_address_check.py` |
| `/etc/systemd/system/asterisk-firewall.service` | `deploy/nas/firewall/` | loads that file at boot (before Docker), only if the table is not there already; enabled |

What gets through to Asterisk:
- **VoIP.ms** (`208.100.60.6`) on the home network: the registration, and incoming calls to Judi's number.
- **The Judicom**, over Tailscale (`tailscale0`, Asterisk's port 5060 there): Tailscale's own rules accept everything that comes
  over Tailscale, so the rule above does not apply there.
- Nobody else's SIP on the home network.  (The rule is IPv4 only; Asterisk listens on IPv4 only, so that is enough.)  The RTP
  (voice) ports are not filtered.

**VoIP.ms changing the server's address is handled by itself**: `voipms-address-check.timer` (root, hourly; installed with
`deploy/nas/firewall/install_address_check.sh`) runs `/usr/local/sbin/voipms_address_check.py`, which looks up `chicago4.voip.ms`
and ADDS any new address (never removes) to the firewall's `voipms` set (live, and in `/etc/asterisk-firewall.nft` for the next
boot) and to the `match=` line of `voipms-identify` in `voipms.conf` (then a pjsip reload).  A lookup that fails, or gives a
private address or too many, changes nothing and writes a WARNING.  See what it did: `journalctl -u voipms-address-check`;
what it would do: `sudo python3 /usr/local/sbin/voipms_address_check.py --dry-run`.  (On 2026-11-03 the address was
`208.100.60.6`.)

See the live rules: `sudo nft list table inet asterisk_test` (all of them: `sudo nft list ruleset`).

## 3. The Judicom

Raspberry Pi 3 Model A+, Raspberry Pi OS without a desktop, user `joe` (in the groups `video render input gpio audio`), Tailscale
installed and logged in (its name there: `judicom`), **time zone America/Chicago** (`sudo timedatectl set-timezone America/Chicago`:
the screen's clock and the 9 pm - 6 am night clock go by it).

**What the screen shows** when no call is going on: the photos, 15 s each; after every 5 photos, for 30 s, the next of four screens in
turn: the info screen (day, date, time, the next 5 events with countdowns), a Bible verse, the weather (where Judi lives, today and
the next 5 days, from Open-Meteo; left out when there is no internet, or when the site file below has no place), and a joke; a screen
with nothing to show is skipped.  From 9 pm to 6 am the night clock (time and date, dim).
Settings at the end of `software/judicom/config.py`.  To see the photos and the info screen at night (setting up, showing
someone): `touch ~/judicom-awake` on the Judicom; it pauses the night clock for 2 hours (or until `rm ~/judicom-awake`).

    sudo apt install python3-pygame python3-pil python3-gpiozero python3-lgpio python3-pyte alsa-utils baresip
    git clone https://github.com/calphool/Judicom.git ~/Judicom

| File on the Judicom | From | Notes |
|---|---|---|
| `/boot/firmware/config.txt` | the Pi OS default, plus a line at the end | `gpio=25=op,dl`: the ringer amplifier's switch (GPIO 25) is held low (off) from power-on, before the phone program starts (docs/HARDWARE.md, "Ringer amplifier switch").  Backup of the file before it: `config.txt.before-gpio25-2026-11-10` |
| `~/.asoundrc` | `deploy/judicom/asoundrc` | names the cards: `judicom_handset` (USB card `Device`), `judicom_ring` (`Headphones` jack), `judicom_mic_boost` (USB mic, with a software gain control).  The USB adapter's microphone is **mono** (`slave.channels 1`) |
| `~/.baresip/config` | `deploy/judicom/baresip/config` | binds to `tailscale0`; `ctrl_tcp` on `127.0.0.1:4444` (the phone program's connection); `call_max_calls 1` (a second caller gets busy); `audio_alert alsa,null` (baresip does not ring: the phone program does); `statmode_default off` (no live call-status line: under systemd it piles up into one huge journal entry, `[blob data]`, during every call) |
| `~/.baresip/accounts` | `deploy/judicom/baresip/accounts.example` | the password is the one in `judicom.conf` on the NAS |
| `~/contacts.txt` | **fetched from the NAS** by the `judicom-contacts-sync` timer (at boot, then every 10 minutes) | a copy of Judi's caller list: the two buttons and the names shown for incoming calls.  Local changes are overwritten.  Fetch now: `sudo systemctl start judicom-contacts-sync`; log: `journalctl -u judicom-contacts-sync` |
| `~/events.txt` | **fetched from the NAS** with the caller list | a copy of Judi's events list, for the info screen |
| `~/verses.txt` | **fetched from the NAS** with the caller list | a copy of Judi's verse list, for the verse screen |
| `~/jokes.txt` | **fetched from the NAS** with the caller list | a copy of Judi's joke list, for the joke screen |
| `~/people/` | **copied from the NAS** with the caller list | a copy of `/home/pi/judicom/people/`: the people pictures for the call screens (section 2).  Only changed pictures are fetched (compared by sha256); at most 5 MB each and 50 MB altogether |
| `~/.ssh/judicom_sync` | `ssh-keygen -t ed25519 -N "" -C judicom-contacts-sync -f ~/.ssh/judicom_sync` | the key that fetches the list; its public half goes on the NAS (section 2) |
| `~/photos/` | **copied from the NAS** by the `judicom-photo-sync` timer (2 min after boot, then every hour) | a copy of `/mnt/8tbdrive/Photos/Judi`, **pictures it can show (.jpg .jpeg .png .bmp) and .meta captions only**: videos and other formats the mail importer saves there stay on the NAS (Jellyfin), so they cannot fill the card.  Pictures removed there go here too.  Nothing is changed if the NAS can't be reached, its folder has no pictures (drive not mounted?), copying the new photos would leave less than 4 GB free on the card (`PHOTO_KEEP_FREE`; a "nearly full" warning in the log), or more than half of the pictures would go (`python3 -m judicom.photo_sync --force` by hand if that is meant).  Fetch now: `sudo systemctl start judicom-photo-sync`; see first: `python3 -m judicom.photo_sync --dry-run`; log: `journalctl -u judicom-photo-sync` |
| `~/.ssh/judicom_photos` | `ssh-keygen -t ed25519 -N "" -C judicom-photo-sync -f ~/.ssh/judicom_photos` | the key that copies the photos; its public half goes on the NAS (section 2) |
| `~/judicom-site.conf` | `software/judicom-site.example.conf` | **not in git**: the place for the weather screen (name, latitude, longitude, time zone) and the names Judi goes by in captions.  Without it: no weather screen.  After a change: `sudo systemctl restart judicom-phone` |
| `~/judicom-splash.png` | your own picture (upright, about 600 x 1024) | **not in git**: the boot picture; `judicom_splash/install_splash.sh` turns it for the panel and installs it (without it: a plain stand-in) |
| boot picture | `judicom_splash/install_splash.sh` | |
| services | `bash ~/Judicom/software/systemd/install_services.sh` | `judicom-baresip`, `judicom-phone`, and the `judicom-contacts-sync` and `judicom-photo-sync` timers; also keeps the boot picture up until the first photo and turns off the login prompt on the screen |

baresip's controlling connection takes **one client at a time**: while `judicom-phone` runs, do not use
`python3 -m judicom.calls` (it knocks the phone off the line).  Stop the service first.

### Wi-Fi

NetworkManager joins the best known network it can see.  Joe's phone hotspot `JOE5G` has priority 100, the nursing home's
guest network `OCC-Guest` 50, the home network 0.  So whenever the Judicom is choosing a network and the hotspot is on, it takes
the hotspot: at a new place for the first setup, or when the Wi-Fi there fails; otherwise it uses `OCC-Guest`.  With no known
network in reach it keeps the photos going, a button shows "The phone is not working." (see the offline alert above), and
NetworkManager keeps retrying (after a few failures it pauses about 5 minutes, then tries again).

The saved networks (the passwords are not in this repo):

    sudo nmcli connection modify JOE5G connection.autoconnect-priority 100     # (already done)
    sudo nmcli connection add type wifi con-name OCC-Guest ssid OCC-Guest wifi-sec.key-mgmt wpa-psk \
         wifi-sec.psk "PASSWORD" connection.autoconnect yes connection.autoconnect-priority 50     # (already done)

Another network, joined on the spot (priority 0 unless changed as above):

    sudo nmcli dev wifi connect "NETWORK" password "PASSWORD"

### The system log

Raspberry Pi OS keeps it in memory only, so a restart would erase what happened before it.  `install_services.sh` installs
`software/systemd/journald-judicom.conf` as `/etc/systemd/journald.conf.d/90-judicom.conf`: kept on the card, a new file every
hour, nothing older than a day, at most 50 MB (and always 1 GB free).  The boot before the current one: `journalctl -b -1`.

### Checks

    systemctl is-active judicom-baresip judicom-phone
    journalctl -u judicom-phone -f            # mode changes, calls, which photo
    journalctl -u judicom-baresip -f          # registration ("200 OK"), calls

baresip's first start at boot usually fails once (`tailscale0: No such device`, Tailscale is not up yet) and the 5 s automatic
restart works; its log also shows `module stdio.so: Operation not permitted` (no keyboard under systemd).  Both are expected.

### Reaching it

On the home network: `ssh joe@judicom.local`.  Anywhere else, through Tailscale: `ssh joe@judicom` from a device on Tailscale,
or through the NAS: `ssh -J pi@naspi.local joe@judicom`.

## Maintenance shell

A bash on the Judicom's own screen with a touch keyboard, for when SSH cannot help (a new Wi-Fi network, for instance).  It is on
the **hidden menu**, with the games.  With the handset on the hook and nothing else going on:

1. Hold both buttons for 3 seconds until you hear a bong, then let go.
2. Within 10 seconds tap the corners clockwise, starting top left.  Each one bongs higher, and the fourth opens the menu.
3. Touch **Shell** (or a game, or "Back to the photos"; with seven entries or more they are in two columns).  The menu goes back to the photos by itself after a minute untouched,
   and closes when the handset is lifted or a call comes in.

A wrong tap, a wait of more than 10 seconds, the handset or a call ends the sequence without a sound.  `exit` goes back to the
photos, and so do 10 minutes without a key, **even if a command is still running**: start anything long with `nohup`.

- It is an ordinary bash as `joe`, so `sudo` asks for the password as usual.  What is typed is not logged.
- The phone keeps working: a call or the handset takes the screen, and the shell is there again afterwards.  Messages wait.
- It runs inside the phone program, so restarting `judicom-phone` closes it, and it is not there if the phone program is down.
- Wi-Fi: `sudo nmcli device wifi list`, then `sudo nmcli --ask device wifi connect "NAME"` (`--ask` keeps the password off the
  screen; `joe` needs `sudo` here because a shell started by a service has no login session to authorise the change).
- It needs the touch screen and `python3-pyte`; without them the phone runs as usual and says so in its log.
- The touch screen comes back by itself after a USB dropout, within about 5 seconds.

## Hidden game

An arcade game (`software/judicom/game.py`): a formation of raiders marches from side to side and down, and you shoot them
from a turret at the bottom, behind four shelters.  It is **Invaders** on the hidden menu (see "Maintenance shell" for the
knock that opens the menu).  The games on the menu, in order, are the `games` list in `software/judicom/main.py`.

- Left button: move left.  Right button: move right.  Both together: fire (hold them to keep firing).
- **Lifting the handset ends it**, and so does a call coming in (its sound stops first, so the ringer has the speaker).
  After "game over", both buttons start a new game; left alone for 30 seconds it goes back to the photos.
- The sound is on the ringer speaker (`GAME_LEVEL` in `config.py`).  The high score is kept in `/home/joe/.judicom-game-best`;
  delete the file to start it again.
- The game moves in fixed steps of 1/60 s.  The Pi 3A+ draws about 40 frames a second (the log says how many when it closes);
  the game's speed does not depend on that.
- All its pictures and sounds were made for the Judicom (`game_art.py`, `game_sound.py`).

## Brick Breaker

The second game on the hidden menu (`software/judicom/bricks.py`): a paddle, a ball and 8 rows of 14 bricks (red 7 points,
orange 5, yellow 3, green 1).  Left and right buttons move the paddle; both together (a new press) launch the ball, and start a
new game after "game over".  Where the ball meets the paddle steers it: the middle straight up, the ends up to 60° off.
The ball quickens every 12 bricks and the first time it gets above the wall; each new wall starts a little quicker.
Three balls; the handset ends it, as with Invaders.  Its high score is in `/home/joe/.judicom-bricks-best`.

## Mars Patrol

The third game on the hidden menu (`software/judicom/mars.py`): a six-wheeled rover drives itself across Mars through five
courses (Martian Plains, Red Highlands, Crater Fields, Rocky Escarpment, Hostile Territory) of five checkpoints each, then
round again, harder.  Left: slower.  Right: faster.  Both (a new press): fire forward and up, and jump if on the ground (no
double jumps).  The faster the rover, the longer the jump: the widest craters need speed.  A lost rover starts again at the
last checkpoint; three rovers, one more every 10,000 points; a time bonus at the end of each course.

- The game is wide and the screen upright, so its 800 x 600 world is a band across the middle; the sky (score, course,
  progress bar) goes on above it and the ground below.
- Every section is made from a fixed seed, so it plays the same each time.  `autopilot()` drives the title screen's
  demonstration, and the tests use it to drive the courses through: no crash on the ground in two whole rounds.
- Fairness rules, found by watching the autopilot: dropped bombs and shots belong to the ground (so changing speed gets
  out of the way), nothing is dropped near a crater or a ground hazard or while the rover is in the air, and only one attack
  drone and one bomber are in the sky at a time.
- The tune is an original bass groove in E over hi-hats, kept quiet.  There is no engine sound (tried, and taken out).
- Its high score is in `/home/joe/.judicom-mars-best`.  It draws in about 6 ms a frame on the Pi 3A+.

## Meteoroids

The fourth game on the hidden menu (`software/judicom/meteor.py`): a ship among drifting rocks in a world that wraps round at
every edge.  Large rocks split into two medium, medium into two small (20, 50 and 100 points); enemy craft cross now and then
and shoot back (200 and 1,000 points).  A cleared field brings a bigger wave.  Left / Right: turn.  Both, tapped (let go
within half a second): fire.  Both, held half a second: thrust, never a shot.  The ship drifts on after thrust: no friction.

- It uses the whole visible screen (a wrapping world does not care about its shape) and is drawn in lines straight onto the
  screen, not turned and scaled as a picture: sharp lines, about 5 ms a frame on the Pi 3A+ (10 ms with 30 rocks).
- Its high score is in `/home/joe/.judicom-meteor-best`.

## Stellar Stronghold

The fifth game on the hidden menu (`software/judicom/stronghold.py`): a cannon in the middle behind three rings of twelve
shield segments (blue, yellow, red), each ring turning its own way.  Two hits break a segment; shoot a way through all three
to the cannon for 1,000 points, a ship more and a quicker stronghold.  Break a whole ring and it grows back.  The cannon
fires out wherever the gaps line up; three mines hunt the ship, round the walls (intact segments stop them as they stop
shots).  The ship and controls are Meteoroids' (`meteor.Pilot`): Left / Right turn, both tapped fire, both held thrust.

- Shots move at most 2 pixels between checks against where each segment really is then; the cannon fires only if its shot
  would get through the rings as they will have turned.
- Fixes found in play: a lost ship's mines no longer guard the start (no new ship came); mines no longer pass through
  intact segments, and were calmed down.  Its high score is in `/home/joe/.judicom-stronghold-best`.

## Lunica

The sixth game on the hidden menu (`software/judicom/lunica.py`): groups of alien craft swoop in on curving paths (two of
the five ways in come down through the fighter's row) and settle into a formation of 4 commanders, 16 interceptors and
20 scouts; then they dive at the fighter, shooting, and climb back.  A commander may hover half-way down with a capture
beam: a fighter caught in it is carried off.  Shoot that commander while it dives and the fighter comes back to dock
beside yours: two fighters, two streams of shots.  Stage 3, and every fourth after it, is a bonus stage.  Left / Right:
move.  Both held: stop and fire again and again (two shots up at a time per fighter).

- Its own tunes: a three-part C-major opening as a game starts, a rapid A-minor run when a fighter is caught.
- The flight paths are joined Bezier curves and arcs (`Path`); enemies turn to the way they fly.
- Its high score is in `/home/joe/.judicom-lunica-best`.  With seven entries the hidden menu is in two columns
  (`menu.MIN_H`).

## Plume Knights

The seventh game on the hidden menu (`software/judicom/plume.py`): a knight on a golden plume-bird jousts with riders on
drakes (novices, veterans, elites) over a molten lake.  No pressing in time: Left / Right held flies that way (with
inertia) at the same height, the bird flapping just enough; both held climbs, keeping its speed; neither: it sinks and
slowly slows.  Meet a rider
with your lance higher and they are unhorsed, leaving an egg: pick it up (250, 500, 750, then 1000 in a row) before it
hatches into a better rider.  Lances within 8 pixels: both bounce.

- A single button turns the knight only once it has been held 0.12 s on its own (the other up): a button let go a
  moment late after climbing is no turn.
- Waves 1-7 follow the specification's table, then eight riders, more of them elite.  Waves 3, 7, 11 ... are survival waves
  (3000 for losing no knight); 8, 13, 18 ... are egg waves (eggs everywhere; 3000 for gathering all of them).
- The shore crumbles at waves 4 and 7.  From wave 4 the fire serpent rises at a knight flying low over the lake: hold both
  for half a second to break free.  A wave that goes on past 45 s (less later) brings the raptor: only a lance in its head
  brings it down (1000).
- The cast is its own (plume-bird, drakes, serpent, raptor); the opening march (D major, three parts) was written for it.
- Its high score is in `/home/joe/.judicom-plume-best`.

## Hidden keypad

A touch-tone keypad on the screen, for calling any number from the Judicom (for family or staff; Judi has her two buttons).
With the handset **up** (the choose-who-to-call screen, or the yellow "please hang up" one):

1. Tap the top left corner twice, then the top right corner twice, each tap within 4 seconds of the last.  Each tap bongs
   higher, and the fourth opens the keypad.  A wrong tap or a longer wait starts again without a sound.
2. Dial: the dial tone stops at the first digit and each key plays its touch-tone.  "Delete" takes back the last digit.  The call
   goes out by itself once the number is complete: 10 digits, or 1 and 10 digits (Asterisk's `from-judicom` allows nothing else).
   If the number is in the caller list, the screen shows the person's name.
3. During the call the keypad stays up, and its keys (with `*` and `#`) send touch-tones down the line, for menus.  They go as
   SIP INFO (`;dtmfmode=info` in `~/.baresip/accounts`, `dtmf_mode=info` in `judicom.conf`): baresip's RTP touch-tones last no
   time at all, and Asterisk ignores them.  Nothing is heard in the earpiece when a key is pressed (the call has the handset's
   sound card), and a cell phone called this way often plays nothing either; a menu (voicemail, a pharmacy) hears them.  When the call ends or does not get through, the keypad comes back; hanging up closes it.

911 shows "Emergency calls cannot be made from this phone" (the line has no emergency service), and a number starting with 0 or
1 0 / 1 1 is refused too.  A minute without a key: the "please hang up" screen.  Settings: `KEYPAD_SECONDS` and
`KEYPAD_KNOCK_SECONDS` in `software/judicom/config.py`; the code is `judicom/keypad.py` and `judicom/keypad_view.py`.

## Backup of the SD card

The whole card, as an image, while the Judicom runs, **at home only** (it goes over the home network; over Tailscale the copy
stalls while the card is frozen, which on 2026-11-04 left the Judicom frozen until it was unplugged).  On the Judicom:

    bash ~/Judicom/deploy/judicom/backup_judicom.sh --trial     # measures the speed and the image size; tries the freeze and
                                                                # the watchdog; the phone is off for about a minute
    bash ~/Judicom/deploy/judicom/backup_judicom.sh             # the backup: the phone is off for about 6 minutes, 25 at most

It stops the phone and the syncs, moves the system log to memory, and runs `backup_stream.sh` as root: it freezes the main
partition (`fsfreeze`) and writes the start of the card and the boot partition (dd) plus the main partition's used blocks
(free space as zeros) to the NAS through zstd.  It unfreezes whenever it ends (done, error, Ctrl-C), a watchdog
inside it ends the copy after 25 minutes (under the 30 that set off the offline alert), and a separate guard unfreezes after
28 minutes even if it were killed.  Every 30 seconds it notes in `/run/judicom-backup-progress.log` (in memory, kept until the
next backup or reboot) what the card has given, what has gone out over Wi-Fi and what each thread of the copying programs is doing, how much CPU time zstd has used (busy computing, or waiting for the CPU?) (and, when the card has stopped being read, where each is waiting in the kernel), so a stuck
copy shows which stage stopped.  In a terminal, step 2 shows a progress bar of how far through the main partition the copy is (it
stays at 0% for the first half minute, the boot area, and speeds up in the free space near the end); if the spinner turns but the
MB stand still, the copy is stuck.  It starts the phone again itself as soon as the card is unfrozen.  The main partition is read by `copy_used_blocks.py`: the used blocks
(from `dumpe2fs`, read-only) as they are, the free ones as zeros, i.e. the image `e2image -ra` makes (plus the backup
superblocks).  Not e2image itself: its "is it mounted?" check creates `/.ismount-test-file`, which waits forever on a frozen root
(found with strace on 2026-11-04; a loop device does not hide the mount, device-mapper refuses a mounted partition).  The NAS keeps the upload as a hidden unfinished file until `commit`: only if its SHA-256 matches what the Judicom
sent and it unpacks does it get its real name (so a cut-off upload never looks like a backup).  While frozen nothing can start `sudo` (it writes a session record):
if something ever does hang, wait for the guard (28 minutes) or unplug the Judicom (a frozen card is in a clean state).

- On the NAS: `/mnt/2tbdrive/judicom-backups/judicom-<date-time>.img.zst` (+ `.sha256`), the newest 5 kept.  The Judicom's key
  `~/.ssh/judicom_backup` may only store, commit and discard (speed test): `restrict,command="/home/pi/judicom/receive_backup.sh" ...`
  (`deploy/nas/judicom/receive_backup.sh`).
- **Putting a backup on a new card** (as large as the old one, or larger): copy the `.img.zst` to a computer, then either
  Raspberry Pi Imager -> "Use custom" -> the file, or
  `zstd -dc judicom-....img.zst | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync` (sdX: the new card; check with lsblk!).
  The card is then the Judicom as it was at the backup, with the same Tailscale identity, keys and Wi-Fi networks.
- Make one after big changes, and keep a spare card with a recent backup on it.
- **With the card out** (the Judicom shut down, its card in a Linux computer's card reader):
  `bash deploy/judicom/backup_sd_card.sh /dev/sdX` from a clone of this repository on that computer.  It only reads the card:
  it checks the device is about the size of the Judicom's card and asks first, unmounts any partitions the computer opened,
  copies the whole card through zstd to the same NAS folder (`judicom-<date-time>.img.zst` + `.sha256`, over `pi@naspi.local`),
  then unpacks it on the NAS and compares checksums ("GOOD: the copy is exact").  For when the Judicom cannot run;
  `naspi.local` is only found on the home network.
- If the Judicom's card is ever changed for a different size, check `backup_judicom.sh`: it expects the main partition to reach
  the end of the card.

## 4. Adding someone who may call Judi

Easiest: the **Callers** page of the housekeeping website (section 2).  By hand: add a line `<number> | <name> | <relationship>` to `/home/pi/judicom/contacts.txt` on the NAS.  Within 10 minutes they can ring
through, and within 10 minutes their name shows on the Judicom.  For both at once:

    python3 /home/pi/judicom/apply_contacts.py                  # on the NAS
    sudo systemctl start judicom-contacts-sync                  # on the Judicom

Removing someone works the same way.  To change who the buttons call, move `left` / `right` to another line.

## 5. What is not in git (back it up somewhere private)

- NAS: `/home/pi/judicom/contacts.txt` (Judi's caller list), `voipms.conf`, `judicom.conf` (passwords), the two message WAVs (they
  speak the contact number)
- NAS: `/mnt/8tbdrive/Photos/Judi` (Judi's photos; the Judicom only has a copy)
- NAS: `/home/pi/judicom/watch.env` (alert address, ping URL), `/etc/naspi-backup.env`, `/home/pi/jellyfin-mail-importer/config.env`
  (Gmail app password, Jellyfin key), `/home/pi/judicom/tls` (the website's key; can be made again).  The NAS's weekly backup
  (section 2) has all of these, but only on the NAS's own drives.
- Judicom: `~/.baresip/accounts` (password), `~/.ssh/judicom_sync`, `~/.ssh/judicom_photos` and `~/.ssh/judicom_backup` (can be made again),
  `~/judicom-site.conf` (where Judi lives), `~/judicom-splash.png` (the boot picture)
- Your own computer: `~/.config/judicom/private-words.txt`, the private list for the pre-commit hook (`.githooks/pre-commit`,
  turned on per clone with `git config core.hooksPath .githooks`; the top of the hook explains the list)
- VoIP.ms portal settings (section 1)
