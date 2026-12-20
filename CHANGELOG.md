# Changelog

Newest first. After you download, `sha256sum check-node.sh` should match the fingerprint
in README.md.

## 1.7.0 (2026-12-20): always says how long the node has been running

- **New line in the Clock section, every run:** "this node has been running for 12 minutes
  3 seconds (started 2026-12-20 14:36)". It tells you how long since the last start-up.
- **The "how far behind" note now shows for anything of 10 seconds or more** (it was a minute).
  Under 10 seconds it says "its clock was already right when it started (it was off only a
  moment, or this node has a clock battery)". Before, a quick reboot showed nothing.
- If the clock dates cannot be read from the helper's record, nothing is said about
  "behind" (no wrong claim).
- Tests: 73/73.

## 1.6.0 (2026-12-14): how far behind the clock was, and times in plain units

- **New yellow NOTE in the Clock section:** when the node started, its clock was about
  "40 minutes 10 seconds" behind (it can be hours or days). On a node with no clock battery
  (a Pi) the clock starts where it stopped, so this is about how long the node was off.
  It is worked out from the clock helper's own record: the start-up line carries the clock's
  wrong time, the "clock synchronized" line the real time, and the seconds since start-up
  are taken out. Shown only when it is a minute or more, and only when both times can be
  read; otherwise nothing extra is printed.
- **Times are written in plain units:** "27 seconds", "2 minutes 6 seconds",
  "17 hours 20 minutes 42 seconds", "1 day 2 hours 3 minutes 4 seconds". Never a long count
  of seconds. This also applies to "the clock was set ... after the network came up".
- Tests: 70/70, including both real logs from the car node 684974 (off overnight, 17 hours
  behind; off 40 minutes, 40 minutes behind).

## 1.5.3 (2026-12-14): clock line no longer shows a made-up delay

- Fix: on a node with no clock battery (a Pi), the clock can start many hours behind and then
  jump to the right time. Check Node worked out "clock set N seconds after the network came
  up" from the dates in the log, so it showed a huge wrong number (for example 62451 seconds
  on the car node 684974). It now counts seconds since start-up, which a clock jump cannot
  change. The node was never affected; only that one line was wrong.
- Tests: 63/63, including this exact case.

## 1.5.2 (2026-12-10): update line right in the terminal

- When the red **NEWER VERSION** line for the 44Net + Tailscale setup script shows, Check Node
  now also prints the one-line update on its own line, ready to cut and paste:

  ```
  cd ~ && curl -fLO https://raw.githubusercontent.com/k4jlb/asl3-44net-tailscale/main/setup-44net-tailscale.sh && sha256sum setup-44net-tailscale.sh && sudo bash setup-44net-tailscale.sh
  ```

  It is only printed, never run. The setup script shows its changes and asks before changing
  anything. The link to the page's "What is new and how to update" section stays.
- Nothing else changed. Tests 62/62.

## 1.5.1 (2026-12-10): update link goes to the green update section

- The red **NEWER VERSION** line for the 44Net + Tailscale setup script now links to
  `#what-is-new-and-how-to-update` on that page: a green box with the one-line update at the
  top and a short "what is new" list. (Before, it went to "Update, undo, version", where the
  update sat next to the red undo boxes.)
- Nothing else changed. Still looks only and changes nothing. Tests 62/62.

## 1.5.0 (2026-12-10): its own GitHub page

- Check Node now has its own page: https://github.com/k4jlb/asl3-check-node
- Same checks as 1.4.0 from the 44Net + Tailscale page. What changed:
  - The red **NEWER VERSION** line for Check Node now looks here, and its cut-and-paste
    update line downloads from here.
  - The NEWER VERSION line for the 44Net + Tailscale setup script (only shown when that
    script set up the node) still looks at the 44Net + Tailscale page, and its link now goes
    straight to that page's "Update, undo, version" section.
  - FIX lines for setup and firewall problems now say "Step 3 / Step 4 on the 44Net +
    Tailscale GitHub page", since this page has no such steps.
- Still looks only and changes nothing.
- Tests: tests/test-check-node.sh, 62/62. The tests no longer depend on how long the test
  computer has been running.

## Before 1.5.0

Versions 1.0.0 to 1.4.0 were part of https://github.com/k4jlb/asl3-44net-tailscale
(see its CHANGELOG.md). That copy keeps working there.
