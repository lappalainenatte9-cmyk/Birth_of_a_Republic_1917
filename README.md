# Birth of a Republic: 1917

A mod of [Social Democracy: An Alternate History](https://red-autumn.itch.io/social-democracy) by Autumn Chen, set in Finland after independence.

## Status

Playable as the **SDP** (from December 1917), the **National Progressive Party** or the **National Coalition Party** (both from December 1918, after a White victory) until the Mäntsälä rebellion of February 1932. Each party has its own factions, advisors, party cards and bills.

Also: a Government tab (historical cabinets 1917-1925, coalition talks, cabinet stability, a Government Affairs deck), four interest groups (farmers, industry, labour, middle classes), party congresses that decide the leading wing, and animated seat diagrams for Parliament, the 300 presidential electors, town councils and congress delegates.

The SDP campaign:

- **Crisis (December 1917 - January 1918):** weekly turns. Party affairs and Parliament decks; avoid the civil war, or prepare for it.
- **Civil war (February - May 1918):** weekly turns. A separate Civil War deck and an interactive war map (General Staff card): click a district to attack or reinforce. White victory, Red victory or armistice.
- **Politics (1918 - 1919):** two turns a month. Prison camps or reconstruction, the monarchy question, the parties reorganize, the March 1919 election.
- **The 1920s and the Depression (1925 - 1932):** historical cabinets to Sunila II, elections in 1927, 1929 and 1930, the 1931 presidential election, the Great Depression (a simple economy model), the Lapua movement, the communist laws, and the Mäntsälä rebellion as the finale. Recurring government and opposition events (strikes, scandals, budget holes, ultimatums, no-confidence motions, interpellations...) keep something happening every few months.
- **The republic (1919 - 1925):** monthly turns (or skip three months). The 1919 constitution, the first President elected by Parliament, the Left split of 1920, elections every three years (or earlier if Parliament is dissolved), the 1925 electoral college.

Municipal elections: first in December 1918, then every year (a third of each council renewed). Shown on a map with the ten largest towns and the rural councils.

Town Halls (pinned card, from the first municipal election): a clickable map and list of the ten largest towns. Each town has its own screen with the governing coalition, the council in a seat diagram, and a table of parties marked Gov./Tol./Opp. Where we sit on the town board we can enact policies (one measure every three months per town); anywhere we can campaign, and where we are in opposition we can open coalition talks.

Parliamentary elections: 16 districts of the time, d'Hondt, electoral alliances (vaaliliitot) that you can propose to other parties, and a results map. The Polls tab uses exactly the same calculation as election day. Parliament: bills are voted on party by party; you can lobby before the vote. Presidential elections: by Parliament in 1919 and by 300 electors from 1925, up to three ballots, with deals for your party's votes.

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

## Sandbox

- **Party Headquarters** (pinned card): chairman (three historical candidates per party, each with lasting effects), a programme of up to three planks, the party newspaper, membership drives, and a news feed of what the other parties are doing.
- **Cabinet Office** (pinned card, when in government): claim ministries in portfolio talks, then launch initiatives from each ministry you hold.
- **Drafting Office**: draft one of 16 laws, see the whip count party by party, offer concessions, and put it to a vote.
- **Rival parties** campaign, pass their own laws, attack or court you, and sometimes offer pacts.

## Alternate and historical storylines (v0.8)

- **Red Finland** after a Red victory: the form of the republic, which parties may stand, recognition, Soviet pressure and the White underground.
- **Prohibition**, the **Åland question** and the **East Karelian expeditions**.
- **The kinship wars** (v0.10-0.11): a front on a map of East Karelia, a negotiated white peace bargained region by region with leverage, new electoral districts and towns for annexed land, and the Karelian question: integration as a province, or an autonomous Karelian Council with its own elections.
- **Game report** in the Library: copy it into a bug report.
