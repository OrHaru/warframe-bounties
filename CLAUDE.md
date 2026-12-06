# Warframe Bounties

A Streamlit page that shows the current Warframe bounties for three hubs, so I
don't have to run a notebook: Cavia (Sanctum Anatomica), the Holdfasts
(Zariman) and the Hex (Hollvania / 1999).

## Deployment

- Hosted on Streamlit Community Cloud from this repo, branch `main`, main file
  `bounties_app.py`.
- Every push to `main` redeploys the app within about a minute.
- The repo must stay **public**: the free Streamlit plan allows only one private
  app, and I already use that slot for another app.
- `requirements.txt` needs `streamlit>=1.37` (auto-refresh uses
  `st.fragment(run_every=...)`).

## Files

- `bounties_app.py`: the whole app.
- `requirements.txt`: dependencies.

## Where the data comes from

| Data | Source | Cache |
|---|---|---|
| Current node, bonus challenge and Hex ally per tier, rotation end time | `https://oracle.browse.wf/bounty-cycle` | 60 s |
| Node id → node name and mission type | WFCD `solNodes.json` (GitHub, jsDelivr mirror) | 24 h |
| Challenge id → bounty name and objective text | `ExportChallenges.json` + `dict.en.json` from browse.wf's warframe-public-export-plus (browse.wf, GitHub mirror) | 24 h |
| Cetus day/night | `https://api.warframestat.us/pc/cetusCycle`; when stale, worked out from the bounty expiry (Cetus night = last 50 min of the 150-min rotation) | 60 s |

Kept by hand in the code:
- `CAVIA_TIERS`, `ZARIMAN_TIERS`, `HEX_TIERS`: rewards and Steel Path levels
  per tier (not in the feed). Zariman pays Voidplume Pinions, not standing.
  Hex tier 7 is the Antivirus bounty, with no ally.
- `HEX_NODES`: Hollvania nodes (SolNode850–858), which WFCD doesn't cover.
- `CHALLENGE_HINTS`: keyword fallback for bonus text, used only when the game
  data files can't be downloaded. Match keywords against the last part of the
  challenge path only, never the folders.

## Layout (agreed, keep it)

- One header line: title, green LIVE chip (red STALE), Cetus chip, dim
  "rot / fetched / auto-updates" text, and on the right a big
  "Bounties rotate at HH:MM · in N min" box (amber in the last 10 min, red when
  the rotation has passed and new data hasn't arrived). Refresh button at the
  far right clears the cache.
- Cavia and Holdfasts tables side by side, Hex full width below. Stacks on a
  phone.
- Each hub has its own colour: Cavia teal `#2BA89E`, Holdfasts gold `#C9A227`,
  Hex pink `#D94F86`.
- Table columns: T · Node (mission type in grey under it) · Bonus (bounty name
  in bold, objective under it; hover shows the raw challenge id) · Ally (Hex
  only) · Reward (SP levels under it). Compact rows, about 15 px text.
- The page re-runs every 60 s on its own (`AUTO_REFRESH_SECONDS`).
- Times are shown in Asia/Jerusalem.

## How I like to work

- Before changing how the page looks, show me a preview first (an HTML mock-up
  of the change with example data), and only change the app after I say go.
- Explain things plainly; I'm not a developer.

## Open issue: wrong bonuses from the feed (checked 2026-11-13)

The feed gets the **nodes** right but the **bonus challenges** wrong for Cavia.
Compared with the in-game board for the rotation ending 2026-11-13 15:08 local:

| Tier | Node | Feed says | Game says |
|---|---|---|---|
| 1 | Armatus (Disruption) | Cull the Culverin | Air Defense |
| 2 | Persto (Survival) | Big Fish | Chemistry Lesson |
| 3 | Effervo (Assassination) | Clean House | Clean House |
| 4 | Munio (Mirror Defense) | Air Defense | Silence the Murmur |
| 5 | Nex (Exterminate) | Tide of Lohk | Deadly Whispers |

- The app decodes the feed correctly; the feed itself is wrong. browse.wf
  predicts bounties from the game's seed, and the bonus part seems out of date.
- The in-game Normal and Steel Path boards showed the same bonus, so it is not
  a Steel Path vs Normal mix-up. The feed has only one list per hub.
- Holdfasts and Hex bonuses were not checked yet.

### Re-checked 2026-12-06: still wrong for Cavia

Rotation ending 2026-12-06 08:04 local, compared against in-game screenshots
(timer 2h 18m left, so the same rotation). Nodes, mission types, standing and
levels all matched; bonuses for tiers 3-5 did not:

| Tier | Node | Feed says (challenge id) | Game says (matching challenge id) |
|---|---|---|---|
| 1 | Nex (Exterminate) | Wrecking Crew (`EntratiLabDestroyDecorationChallenge`) | same ✓ |
| 2 | Munio (Mirror Defense) | See No Evil, 1 defense (`EntratiLabDefenseActivatePillarEasyChallenge`) | same ✓ |
| 3 | Armatus (Disruption) | Dismantle Demolishers, 5 limbs (`EntratiLabDestroyDemolystLimbsChallenge`) | Silence the Murmur, 150 (`EntratiLabKillMurmurChallenge`) |
| 4 | Persto (Survival) | Deadly Whispers (`EntratiLabDefeatDoppelgangerChallenge`) | Big Fish, 2 Voidrigs (`EntratiLabKillVoidRig[Easy]Challenge`) |
| 5 | Effervo (Assassination) | Clean House (`EntratiLabLootCratesChallenge`) | Cull the Culverin, 42 (`EntratiLabRangedMechWeakpointVeryHardChallenge`) |

So the feed can be partly right, which means there's no way to tell from the
feed alone which Cavia bonuses are correct. Holdfasts and Hex were not
compared this time (I remember them being fine).

Next steps:
1. ~~Check whether it's still wrong~~ (done 2026-12-06: yes).
2. Grey out the Cavia bonuses and mark them "unconfirmed"; keep nodes,
   mission types and rewards as they are. Preview first.
3. Optionally report it to browse.wf with the tables above.

## Testing

Run locally with `pip install -r requirements.txt` then
`streamlit run bounties_app.py`. For a quick check without the network, use
`streamlit.testing.v1.AppTest` with `requests.get` mocked to return a sample
feed, and confirm `at.exception` is empty.
