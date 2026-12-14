# Sunset Angler — Development Notes

A 90-second sunset fishing game in a single static HTML file
(`game/index.html`). One round, one lake, one fading sky: cast as far as
you dare, read the bobber, strike on time, and land as many fish as the
light allows.

## Gameplay design notes

- **Charge-and-release casting.** Hold to charge the cast, release to
  throw. Distance is a skill input, not a dice roll: a well-timed release
  puts the lure in deep water, a sloppy one drops it at your feet.
- **Fake nibbles before the real bite.** The bobber twitches and dips
  without committing. Striking on a fake nibble wastes the cast, so the
  player has to learn the difference between a tease and a plunge.
- **A 0.72-second strike window.** When the bobber goes under for real,
  the player has 0.72 seconds to strike. Fast enough to demand attention,
  forgiving enough that a focused player rarely feels cheated.
- **Tension-bar fish fighting.** Once hooked, the fish is worked in with a
  line-tension bar: too tight and the line snaps, too slack and the fish
  shakes free. Landing a fish is a small balancing act, not a button mash.
- **Seven species, five rarity tiers.** From the common Sunny Perch up to
  the Aurora Leviathan. Farther casts shift the odds toward rarer fish,
  and combo multipliers reward consecutive catches. A species catch log
  and a final haul summary close out each 90-second round.

## Design trade-offs

- **Why a 0.72-second strike window?** Shorter windows (0.4–0.5 s) turned
  the bite into a pure reflex test and punished anyone playing on a
  trackpad or a laggy display; longer ones (1 s and up) made the fake
  nibbles pointless, because there was time to wait and see. 0.72 s sits
  in between: the player must commit on the plunge itself, but a single
  beat of hesitation is survivable. It also keeps the round's rhythm —
  cast, wait, strike, fight — tight enough to fit a satisfying number of
  casts into 90 seconds.
- **Why do farther casts favour rarer fish?** Distance is the one skill
  the player fully controls, so it is the natural place to hang the
  reward curve. Making deep water richer gives the charge mechanic a
  purpose beyond spectacle: every cast becomes a small decision between a
  safe short throw with common fish and a committed long throw that risks
  overshooting the charge for a shot at the top rarity tiers. The odds
  shift rather than gate, so a lucky short cast can still surprise, and
  the Aurora Leviathan stays rare even at maximum range.
- **Why fake nibbles instead of a plain bite timer?** A timer teaches the
  player to wait; fake nibbles teach the player to watch. The tease dips
  create the tension that makes the real plunge feel earned, and they
  give the strike window something to be measured against.
- **Why 90 seconds?** Long enough for a combo to build and for the catch
  log to start filling in, short enough that a bad round costs nothing
  and the "one more cast" urge wins. The sunset backdrop sells the limit:
  when the light goes, the fishing stops.

## Known limitations

- **Single file, no persistence.** The game is one static HTML file with
  no backend and no saved state: the catch log and best haul reset on
  reload, and there is no leaderboard.
- **Desktop-first input.** Mouse, touch, and Space all work, but the
  charge-and-release timing was tuned with a mouse; touch play is
  functional rather than finely balanced.
- **No sound design.** The round is silent — bite cues are visual only,
  which makes the fake-nibble read harder for players who would benefit
  from an audio tell.
- **Fixed species table.** The seven species and their rarity weights are
  hard-coded; there is no weather, time-of-day, or bait system to vary
  what bites between rounds.
- **One lake, one backdrop.** The sunset scene is a single fixed
  composition, so repeat rounds look identical even when they play
  differently.
