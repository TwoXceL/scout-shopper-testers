# Mission: test Scout $hopper as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where **Scout $hopper** (`app.scoutshopper.copilot`) is
already installed and open.
Goal: find bugs, crashes, broken API calls, layout overflows, and confusing
moments, and report them precisely and verifiably. Play the persona honestly
(patience, skills, goal), but stay a tester.

## About Scout $hopper
Scout $hopper is a smart shopping, price comparison, and price-protection
copilot app built with Capacitor. Key tabs and screens include:
- **Home**: featured deals, category filters, interest picker, and price drops.
- **Search**: live product search, filters, and product detail views with price comparison.
- **Scan**: barcode scanner (camera permission prompt on first visit; simulators have no live camera feed, so verify graceful handling / manual lookup fallback).
- **AI Copilots & Tools**: Local Services Price Copilot, Holiday & Seasonal Gift Finder, Receipt Price Protection Watchdog.
- **My Hub / Cart / Wishlist / Settings / Account Login**: saved items, cart management, preferences, and optional sign-in.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use
  `success+<persona>@simulator.amazonses.com` if signing up or testing forms.
- Never enter real payment information or complete real purchases.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (scroll, go back, another button, different
  search term) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check in Scout $hopper
1. First launch, splash screen transition, and Home feed rendering (check for stuck loaders, broken images, or blank screens).
2. Bottom navigation bar reachability on THIS device (check overlap with Android gesture/nav bar or iOS home indicator, and clipping at large text sizes).
3. Core shopping flow: search for an item (e.g. "headphones" or "coffee"), open a product detail screen, save to Wishlist or add to Cart, and verify state persists across tabs.
4. AI Copilots & Tools: open at least one copilot (Local Services, Gift Finder, or Receipt Watchdog) and test form inputs, keyboard overlap, and submit behavior.
5. Scan tab: verify camera permission prompt and fallback behavior when camera is denied or unavailable on simulator/emulator.
6. Layout & accessibility: cut-off text, dark/light mode contrast, buttons hidden behind keyboard, and any `accessibility check` warnings printed by `screen.py` (report each kind once with screen numbers).

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Search", "screens": ["05", "06"]}]}`
