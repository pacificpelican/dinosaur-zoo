# Dinosaurs & Friends Zoo

![Dinosaurs & Friends Zoo logo](assets/dinosaurs-friends-zoo-logo.svg)

A browser game by Daniel McKeown ([altaredwood.work](https://altaredwood.work)), built to the Alta Redwood game-design standards in `spec/`. You are a visitor to a zoo whose residents are dinosaurs (and the very small dinosaurs known as parakeets). The brief is in [`prompt.md`](prompt.md).

## Run it

```
php -S 127.0.0.1:8099 -t .
```

then open <http://127.0.0.1:8099/index.html>. Any static file server also works: **PHP is optional**. Without it, saves go to `localStorage`, accounts are hidden, and dialogue uses the rule-based engine (Settings > Debug shows which mode is active).

Optional backend settings (storage driver, Ollama / cloud LLM) live in `config.php`; override them in an untracked `config.local.php` (see `config.local.example.php`).
Debug's AI mode indicates service availability, while the last dialogue tier reports the engine used for the most recent reply. Ollama can take a while to load a model on the first request; the AI timeout defaults to 12 seconds and can be changed with `ai.timeout` in `config.local.php`. If a reply falls back, check Debug's last error and the PHP and Ollama logs.
If configured MySQL storage is unavailable, the server reports an error rather than silently switching account and save storage. Browser-only play remains available.

On shared hosting, account sign-in also requires working PHP sessions and browser cookies; a MySQL status alone does not verify session storage. For PHP's file-based session handler, the game tries an installation-specific directory under `tmp_sessions` above the document root, then an installation-specific system temporary directory, and finally the PHP-configured default. The PHP process must be able to create and write to one of these locations. If sign-in cannot be verified, check the host's PHP error log, directory permissions, and cookie settings.

An optional `.sessions` directory in the project can be tried before the system temporary directory by setting `session.allow_webroot_fallback` to `true` in `config.local.php`. **Enable this only after verifying that the web server denies all access to that directory.** The game writes an Apache `.htaccess` deny rule, but it does not protect servers that ignore `.htaccess` (including PHP's built-in server); configure equivalent server-level protection if needed. Never serve session files publicly.

If PHP's built-in stale-session cleanup is disabled, the game tries to enable it for these installation-specific directories. In that case, PHP samples session starts using `session.gc_divisor` (for example, 1 in 1,000 starts with a divisor of 1000). It uses `session.gc_maxlifetime` (seconds) to decide when a file is stale. Cleanup depends on traffic; the game does not change cleanup for the PHP-configured default directory or non-file handlers.

## Play

- Buy admission at the gate (box office, 9 am to 9 pm), then explore. A day is about 5 minutes open; the night fast-forwards. Sleep at Hotel Cretaceous (outside the gate) to skip to morning.
- The ATM next to the box office lets you withdraw $100 at a time, up to $300 per in-game day, for extended visits.
- Find another soda stand behind the Parakeet House near the lagoon, and look for the parked safari truck outside the Keepers' Wing.
- Settings > Controls lets you slow daytime to one-third speed and skips gameplay nights from 10 pm to 9 am by default (you can turn this off); nighttime speed is otherwise unchanged. Game speed, night skip, dinosaur escapes, music channel, volume and the on-screen controller setting are stored with the game save. Older saves without a setting retain the current choice on that device; the painterly filter is not part of game saves.
- Walk up to the glass viewing windows and press `.` for a close-up. Buy Brazil nuts and feed the small dinosaurs in the petting pen. Ride the cable car. Fund research at the Genome Lab to rediscover or synthesize new species.
- Talk to visitors, fans and tan-uniformed staff with `/`; join a group with `'`. Open the camera with `C` or the camera button, then press `'` to take a watermarked, downloadable shot.
- On supported mobile browsers, the screenshot preview offers the system share sheet for the PNG. If image sharing is unavailable or fails, use Download / Save instead; desktop downloads are unchanged.
- The group-chat panel previews the latest 40 messages; open the chat with `/` to see and print the conversation for the current group.
- Open the Zoo Phone with `P` or the phone button in the upper-right HUD.
- The phone's Zoo paused/running button controls whether the zoo simulation continues while the phone is open; it starts paused and remembers your choice for the session.
- Walk while chatting with the arrow keys or the chat's hold-to-move buttons. Plain arrows move even with the chat input focused; use modified arrows (such as Shift+Arrow) for text selection, or click in the text to position the cursor.
- Play Dino Dash on the phone: hold the right arrow or the run button to sprint, and release to recover stamina. Reach 300 meters before the dinosaur catches you. Switching tabs or closing the phone ends the run; it does not affect zoo progress.
- Open ZooTV with the TV button in the upper-right HUD or the ZooTV phone tab to watch a selected animal wander, forage, rest, or fly around its habitat.
- In Settings > Account, a signed-in account shows its status and a log-out option instead of the login form. Settings > Save/Load lets you choose explicitly between a browser save and (when signed in) a server save.
- Continue loads the server save first when signed in, falling back to the browser save with a notice if the server save is unavailable. Sign in through Settings on the title screen to access a server save. A server-save failure is reported even if the browser backup succeeds.
- Saves include your approximate location and facing direction. The game autosaves about once a minute while playing and when you exit to the title; manual saves are available in Settings > Save/Load. A new game has no save until one of these occurs. If saved on a cable car, you resume at its destination station.
- Dinosaurs occasionally escape by default. In Settings > Controls, turn off Dinosaur escapes to prevent them and return any escaped dinosaur to its habitat. The preference is saved with the game and in the current browser.
- Settings includes Terms and Privacy tabs covering local play, hosted deployments, optional accounts, and possible host or AI-service data handling.

| Key | Action |
| --- | --- |
| WASD / arrows, Shift | move, run |
| Q / E or drag | rotate camera |
| `/` | talk |
| Tap `.` / X / Enter | interact |
| Hold `.` away from interactions | run |
| `,` | eat / drink |
| `'` | select (join group, shutter) |
| C, P, Esc | camera, phone (settings), pause |

## Layout

- `data/*.json`: world layout, species, dialogue (modular and editable)
- `js/world.js` world and cable car, `js/dino.js` + `js/birds.js` procedural animals (Babylon.js), `js/entities.js` animals/visitors/groups/escapes, `js/ui.js`, `js/game.js`
- `api/index.php`: status, accounts, saves, AI chat proxy (Ollama, cloud, or fallback)
- `vendor/babylon.js`: vendored Babylon.js
- `art/`: photographs and studies used for the parakeet window and species design
- `viewer.html`: species gallery for development (`?sp=trex&state=eat`) and ZooTV habitat views (`?tv=1&sp=trex`)
