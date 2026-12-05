# Space rover hackathon plan and research

## Goal and timing

The team is aiming for **most impressive sim**, with **most creative breakthrough** still open. Stop building at **15:00 London time** to prepare footage and a presentation; submission closes at **16:00** and finalist presentations begin at **16:15**, with a hard three-minute limit. These are notes from the team's orientation slides and discussion, not repository rules.

GI sees game frames, follows a short natural-language task, and produces keyboard and mouse actions. We want it to choose driving, routes, and recovery while the simulator supplies terrain and consequences. A separate director that changes prompts should be disclosed in the demo. Record raw footage plus any explanatory overlays, and capture interesting moments as they happen.

## Decision

Use an existing simulator first. Try [SOZO 3D](https://sozo3d.momar.si/) for 15 minutes: can GI move, steer, approach a visible target, and recover from an obstacle? If setup or controls prevent that, switch promptly to [Mars Rally Championship](https://marsrallychampionship.com/play). This is a proposed acceptance test, not a verified GI result.

## Candidate research

| Candidate | Verified features | Practical limit |
| --- | --- | --- |
| [SOZO 3D](https://www.momar.si/simulation/) | Browser rover with MuJoCo physics, Moon/Mars, procedural ground, soil, thermal and battery models. | GI driving has not been tested; custom scenario/source access is unverified. |
| [Mars Rally Championship](https://marsrallychampionship.com/) | Free browser Mars driving, stages, storms, damage, battery telemetry, replay and level editor. [Controls](https://marsrallychampionship.com/blog/mars-rally-beginners-guide): arrows, Space, A/Z, R restart, T last gate. Damage carries across Mars Cup stages. | It is a rally game; its handling and storm wind are tuned for gameplay. GI driving has not been tested. |
| [Mars First Logistics](https://store.steampowered.com/app/1532200/Mars_First_Logistics/) | Physics-based rover construction and cargo delivery on procedural Mars; creative mode and Workshop. Listed Windows storage requirement is 1 GB. | Requires acquisition, installation and setup; no verified custom terrain editor. |
| [ATHENA](https://github.com/shtet100/ATHENA) | Browser-based infinite procedural terrain, four planets, manual driving and built-in pathfinding. | Built-in autonomous navigation could obscure which decisions GI made; reuse license was not verified. |
| [Take On Mars](https://mars.takeonthegame.com/buy) | Rover missions and a 3D scenario editor. | Editor learning and installation cost time. |

## Demo experiment

Choose one legible mission and repeat it under two conditions, such as clear terrain versus dust or a safe route versus a risky shortcut. Log prompt, environment, start state, actions, outcome, damage and recovery. Make it clear which choices were GI's and which came from game systems. The strongest observed behavior, including a revealing failure, should determine the final three-minute story.

## Local integration notes

The repository [README](README.md) documents `gi-remote` for controlling an existing browser/window game and the [SDK](sdk/README.md) for feeding custom frames and receiving controls. Browser games that require pointer lock are unsupported by `gi-remote` according to [starter instructions](starter/README.md). The existing [Tidy Bot](tidy-bot/README.md) illustrates a state-aware director, but its behavior is a different evaluation setup from one fixed mission prompt.
