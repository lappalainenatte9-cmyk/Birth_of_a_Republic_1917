# Birth of a Republic: 1917

A mod of [Social Democracy: An Alternate History](https://red-autumn.itch.io/social-democracy) by Autumn Chen, set in Finland after independence.

## Status

Playable as the SDP from December 1917 to the parliamentary election of March 1919:

- **Phase 1 (December 1917 - January 1918):** from the declaration of independence to the outbreak of the civil war - or, if you manage it, a negotiated peace.
- **Phase 2 (February - May 1918):** the war - the People's Delegation, the Jägers, Brest-Litovsk, Tampere, the German landing - ending in a White victory, a Red victory or an armistice. If war was avoided, a year of peace instead.
- **The 1919 election:** results calculated in the 16 electoral districts of the time with the d'Hondt method, shown on a district map with seat counts and vote-share rings, with national results and seat changes.

During the crisis and the war, each month is split into three turns (early, mid, late).

- Finnish parties and the 1917 Parliament (200 seats), five voter groups, SDP factions (revolutionaries, center, moderates, unions)
- New crisis mechanics: civil war tension, Red and White Guards, party control over the guards, food supply, Russian troops, negotiations with the Agrarians
- 10 party affairs cards, 4 advisors (Manner, Kuusinen, Tanner, Tokoi), 10 events, two endings

Planned: the 1919 constitution and presidential election, the 1920s, the Lapua movement and Mäntsälä (to 1932), and a second playable side (the Senate).

The original German content is kept in `weimar_legacy/` for reference. It is not part of the build.

## Playing the mod

In the original game, open Options -> Mods and enter the URL of this mod's `game.json`, for example:
`https://raw.githubusercontent.com/lappalainenatte9-cmyk/Birth_of_a_Republic_1917/finland-phase1/out/game.json`

## Original game


## Included Libraries

[jquery v1.11.1](https://releases.jquery.com/)

[d3.js v7](https://d3js.org)

[d3-parliament](https://github.com/geoffreybr/d3-parliament)

## Building the game

1. Install [dendrynexus](https://github.com/aucchen/dendrynexus)

2. Run `dendrynexus make-html` in this folder.

To update dendrynexus in `package-lock.json`, run `npm install --upgrade https://github.com/aucchen/dendrynexus`
