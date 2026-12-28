# Mac Build Instructions (for OpenCode / any local AI agent)

When Md Real says "pull this repo and start my Mac build" (or similar),
follow every step below exactly, in order, without skipping the safety
rules. This fork is Md Real's audited copy of Freefall. Build it on his
Mac, sign it with his own identity, install it, and start the MCP server
on localhost only. Report each verification result back to him.

INSTRUCTIONS FOR OPENCODE ON MD REAL'S MAC
Freefall (eyes+hands only) - build from Md Real's fork, connect Muse via MCP
Date: 28 December 2026

GOAL
Build Freefall from https://github.com/codemdreal/freefall on this Mac mini
(M4, Apple silicon), install it, and run its MCP server on localhost only
with a strong token. Muse (remote) is the brain and will connect through
Md Real's own relay later. NO local model. NO provider API keys. NO
third-party subscription.

HARD SAFETY RULES - DO NOT BREAK THESE
1. Never run any curl | sh installer. Never download Freefall from any
   website. Only clone the GitHub fork above and build from source.
2. Never expose the MCP port publicly. No port forwarding, no 0.0.0.0
   binding, no tunnel to the public internet. MCP binds 127.0.0.1 only
   (the code enforces this; do not patch that check away).
3. Do not put any provider API key (OpenAI/Anthropic/Gemini/OpenRouter/
   DeepSeek/etc.) in the environment, .env, or the app. If any exist from
   the old install, remove them.
4. Do not enable Live mode, voice model downloads, or the daily update
   check. Updates happen only by pulling the fork and rebuilding.
5. The MCP token is a password. Never paste it into public chats,
   screenshots, GitHub, or logs. Md Real will give it to Muse securely.

STEP 1 - REMOVE THE OLD OFFICIAL INSTALL
- Quit Freefall if it is running (menu bar icon > Quit, or Cmd+Q in the app).
- Delete the old app: rm -rf /Applications/Freefall.app
  (also check ~/Applications/Freefall.app and the folder it was built in;
  remove that old clone/build folder too so nothing stale runs).
- Remove its support files:
  rm -rf "$HOME/Library/Application Support/Freefall"
- In System Settings > Privacy & Security, the old Screen Recording /
  Accessibility / Microphone entries for Freefall may remain; leave them,
  the new build will re-request. If macOS keeps pointing at the deleted
  app, remove those entries with the minus button.

STEP 2 - CLONE THE FORK
cd ~/Desktop/Muse
git clone https://github.com/codemdreal/freefall.git freefall
cd freefall
git log --oneline -1
(Expect the audited commit 9c899c0 or a descendant of it. If the head is
completely different, stop and tell Md Real before building.)

STEP 3 - BUILD AND INSTALL FROM SOURCE
Requirements: macOS 14+, Command Line Tools (Swift 6), Python 3.11+
(3.12/3.13 preferred). Check: swift --version ; python3 --version
Build with the project's own script (builds the Swift app + Python brain
in .venv, pinned dependencies only, nothing system-wide):
./scripts/install.sh
This creates Freefall.app in the repo folder and writes
~/Library/Application Support/Freefall/brain.json (paths only).
Then install the app:
cp -R Freefall.app /Applications/
(If Freefall.app lands in a different output folder, find it with:
 find . -maxdepth 3 -name "Freefall.app" - and copy that one.)

SIGN IT WITH MD REAL'S OWN IDENTITY (required - unsigned/ad-hoc builds
get blocked by macOS and lose Screen Recording/Accessibility permission
on every rebuild; signing with his own certificate keeps one stable
identity so permissions persist and Gatekeeper stops fighting it):
1. Check his signing identities:
   security find-identity -v -p codesigning
   Use his "Apple Development: ..." identity. Md Real has NO paid Apple
   Developer account and does not need one: a free Apple ID added in
   Xcode creates a Personal Team and an Apple Development certificate,
   which is enough to sign apps for his own Mac. If none exists: open
   Xcode > Settings > Accounts > add his Apple ID > Manage Certificates
   > + > Apple Development, then re-run the check.
   Fallback if Xcode/Apple ID is unavailable: create a stable self-signed
   code-signing certificate in Keychain Access (Certificate Assistant >
   Create a Certificate, type: Code Signing, name e.g. "Md Real Local")
   and sign with that name instead - permissions still persist as long
   as the same certificate is reused. Never use anyone else's identity,
   and never buy a developer account for this.
2. Sign the installed app (replace the name with his exact identity):
   codesign --force --deep --options runtime \
     --sign "Apple Development: <his name> (<team id>)" \
     /Applications/Freefall.app
   If the app ships entitlements the build needs (check the repo for
   *.entitlements), add: --entitlements <that file>
3. Verify:
   codesign --verify --deep --strict --verbose=2 /Applications/Freefall.app
   codesign -dv --verbose=2 /Applications/Freefall.app
   (Authority line must show his identity, not ad-hoc.)
   spctl --assess --type execute --verbose /Applications/Freefall.app
   (Apple Development signing may still say "rejected" for distribution;
   that is fine for his own Mac - what matters is it launches without
   the damaged/unidentified block and permissions stick. Developer ID
   + notarization is only needed to share the app with others.)
4. Keep the same bundle ID and same signing identity for every future
   rebuild, and re-sign after every rebuild - then macOS treats it as
   the same app and Screen Recording/Accessibility stay granted.

Open it once: open /Applications/Freefall.app
Do not disable Gatekeeper globally.

STEP 4 - GRANT PERMISSIONS (Md Real does this part)
In the app onboarding and/or System Settings > Privacy & Security, allow
Freefall for:
- Screen Recording
- Accessibility
- Microphone (only if the app insists; we will not use voice)
Skip any step that asks for a provider/model/API key. If onboarding forces
a model choice, pick the Demo/fake option if offered; otherwise quit
onboarding - the MCP path below does not need a model.
In app Settings: turn OFF the daily update check. Leave mode on
Background (default). Do not enable Drive consent permanently.

STEP 5 - GENERATE THE MCP TOKEN
openssl rand -hex 32
Save the output in Md Real's password manager as "Freefall MCP token".
This exact value is what he will give to Muse securely. Do not commit it,
do not put it in any file inside the repo.

STEP 6 - START MCP (LOCALHOST ONLY, NO PROVIDER)
In a terminal, from the repo folder, with NO provider keys in env:
cd ~/Desktop/Muse/freefall
export FREEFALL_MCP_TOKEN="<the token from Step 5>"
export FREEFALL_PROVIDER="fake:demo"
export FREEFALL_DECIDER="local"
unset OPENAI_API_KEY ANTHROPIC_API_KEY GEMINI_API_KEY OPENROUTER_API_KEY DEEPSEEK_API_KEY AI_GATEWAY_API_KEY TYPESAFE_API_KEY
.venv/bin/freefall mcp --http 127.0.0.1:8766
(If .venv/bin/freefall does not exist, find it: ls .venv/bin | grep freefall,
or use: .venv/bin/python -m freefall.cli mcp --http 127.0.0.1:8766)
Keep this terminal running. The Freefall app must also be running (it is
the eyes/hands backend); keep it open in the menu bar.

Why fake:demo + local: the code defaults point at cloud providers
(OpenRouter/OpenAI/Gemini). fake:demo is a scripted offline provider and
local is an offline decider, so nothing can call out. Muse will use
freefall_observe (see screen) and freefall_act (click/type through the
safety gate), which need no planner model.

STEP 7 - VERIFY IT RESPONDS (from a second terminal)
1. Without token must fail:
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:8766/mcp
   Expect: 401
2. With token, MCP initialize must answer:
curl -s -X POST http://127.0.0.1:8766/mcp \
  -H "Authorization: Bearer <the token from Step 5>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"verify","version":"1.0"}}}'
   Expect: a JSON/event-stream reply naming the freefall server, not 401.
3. Confirm it is NOT reachable from the LAN: the listen address must be
   127.0.0.1 only:
lsof -nP -iTCP:8766 -sTCP:LISTEN
   Expect: 127.0.0.1:8766, never *:8766 or 0.0.0.0:8766.
Report these three results back to Md Real exactly as shown.

STEP 8 - HAND OVER TO CLAUDE
- Md Real gives Muse the token through a secure channel (not public chat).
- Muse wires the relay: Freefall MCP stays on 127.0.0.1:8766; the relay
  connection is outbound from this Mac / through Md Real's own relay with
  its own auth. Nothing on this Mac opens to the public internet.
- First live test together: Muse calls freefall_observe (screen JPEG),
  then one harmless freefall_act in Background mode, safety gate on.
  Esc twice on the Mac stops everything at any time.

IF SOMETHING FAILS
- Build errors: report the exact error text; do not switch to a downloaded
  binary or installer as a shortcut.
- Permission loops after rebuild: the app is signed with a stable local
  identity by install.sh so permissions should persist; if not, remove
  and re-add Freefall in Privacy & Security panes.
- 401 with correct token: check FREEFALL_MCP_TOKEN in the MCP terminal
  matches exactly (32+ chars, no spaces) and restart the MCP process.
