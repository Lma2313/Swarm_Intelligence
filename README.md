# Swarm Intelligence

A small personal simulation of a "blind" ant-like colony, written in C# for Unity. Hobby project.

## Idea

Each agent (called a *cell* in the code) moves in a straight line with a random heading and speed. It has no vision and no central control: it only knows whether it is carrying food and whether it has heard a "shout" from a nearby agent. The goal is to see colony-level behaviour emerge from very simple local rules.

## Rules (as implemented in `Assets/CellScript.cs`)

- When an agent touches food, it becomes *full*, turns around and shouts.
- When a full agent reaches home, the colony scores +1, the agent becomes *empty* and shouts.
- A shout reaches every agent within `shout_range` (25 units). An agent only reacts if its state differs from the shouter's: empty agents steer towards an agent that has just found food, and full agents steer towards an agent that has just delivered food (i.e. towards home).
- Shouts are single-hop: they are not relayed from agent to agent.
- A counter on screen shows the number of deliveries.

## Run it

Made with Unity 2022.3.19f1. Open the project folder from Unity Hub, open `Assets/Scenes/SampleScene.unity` and press Play.
