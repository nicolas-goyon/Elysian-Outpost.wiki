# Welcome to the Elysian-Outpost wiki

## [Brainstormin](BrainStorming)

## Description

The project involves revamping a game similar to StoneHearth, with two primary enhancements. Firstly, we're introducing a novel pathfinding algorithm that retains previously calculated paths, akin to a pheromone trail. This approach aims to facilitate new calculations by utilizing existing, quicker paths. The algorithm is based on A-star, but the cost of each block change is contingent on the block type. For instance, a roadblock is favored over a dirt block, and frequently used blocks are also prioritized.
The second major enhancement is ensuring the game functions on computers without a GPU or, at most, an Intel UHD. The goal is to optimize the game for low-end computers.

Unity will be the chosen game engine for this project.

For more detail of [StoneHearth's description](Description)

## [Project management](Project%20management)

## How to collaborate

The contribution rules are in [CONTRIBUTING.md](https://github.com/nicolas-goyon/Elysian-Outpost/blob/develop/CONTRIBUTING.md).

The file gives the Git Flow branches, the release steps, the commit and pull request formats, the labels, the milestones and the licenses. The style guide and the glossary are in [docs/STYLE.md](https://github.com/nicolas-goyon/Elysian-Outpost/blob/develop/docs/STYLE.md).

The earlier text of this page is in the history of the wiki.