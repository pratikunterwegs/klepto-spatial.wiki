# About Kleptomove

## Basic structure

The Kleptomove simulation was developed for a master's project in the Modelling Adaptive Response Mechanisms (MARM) group. It is a development of the predator-prey co-evolution simulation described in [@netz2017].

Kleptomove is an individual based model and simulates the co-evolution of movement and behavioural strategies. A population of agents 'lives' and moves on a resource landscape grid.
Each grid cell contains food items which agents feed on to gain energy. The resource landscape is structured, i.e., it has more food items in the centre and fewer at the edges. Agents must 'handle' food items for a fixed number of timesteps (or turns) before they can consume it. Food items regenerate on the landscape over time.

## Kleptomove versions

There are two versions of Kleptomove, one in which agents only forage for food items, and another in which agents have a choice of whether to forage or steal from others ('kleptoparasitism'). Agents which steal from another take over its handling, i.e., if the previous owner of the food had handled it for half the required time, the kleptoparasite only has to handle it for the remaining half before gaining the energy.

There are 1,000 non-overlapping generations of agents, with 100 timesteps each. Agents replicate theselves each generation to produce 'offspring', and the number of offspring is related to how much energy they have collected from food items over their 'lifetime'. The genetic mechanism (actually an artificial neural network) controlling the behaviour and movement choice mutates with a fixed probablity of 0.1% at each replication.

Agents' choice of strategy is evolved, i.e., while all agents _can_ steal, not all agents are pre-disposed to do so. Some agents never steal, some steal when there is a high chance of success, and some always try to steal. Stealing as a strategy is initially uncommon in the population, with few agents attempting to steal. This state may continue for tens, if not hundreds of generations. However, in some simulation runs, after a few hundred generations, stealing establishes itself as a viable and common strategy.

It is not entirely clear why kleptoparasitism establishes itself when it does in a simulation run. The low probability of mutations that favour stealing, and the low probability of encountering suitable targets in the sparsely distributed population (which has a density of 0.03 -- 0.06 individuals per grid cell) likely explains the observed pattern that kleptoparasitism evolves faster when population densities are higher.

## Feedback between landscape and behaviour

The establishment of the kleptoparasitic strategy in the population leads to signficant landscape changes. Initially, the landscape structure (more food in the centre, less at the edges) is broken up by agents depleting the central areas of food items. As agents move around the landscape towards areas with remaining food items, the landscape becomes patchy, and agents become locally concentrated at 'resource hotspots'.

This local concentration creates the conditions for kleptoparasitism to become an effective strategy, since it increases the encounter rate between kleptoparasites and their targets. When kleptoparasites become common, they tend to be attracted towards areas where there are many foragers, from whom they can steal. Since kleptoparasites themselves do not forage from the landscape, they reduce the total number of foraging agents, allowing the landscape to regenerate its original structure.
