# Noddy face lab

An interactive study of Noddy, a desk-lamp companion robot: its eye language, servo-ear motion and light ring, on a 3D model you can turn.

Live site: https://jerrywu777.github.io/noddy/

## Portfolio shot mode

Add these to the URL to hide all UI and show one posed state:

| Parameter | Values |
|---|---|
| `shot` | a state key, e.g. `idle`, `answer`, `nudge`, `lamp` |
| `view` | `screen` (screen only, default), `head` (3D head), `robot` (whole robot) |
| `angle` | `front`, `threequarter` (default), `side`, `back` |
| `ears` | `relaxed`, `perk`, `droop`, `back`, `oneUp`, or two angles such as `30,-10` |
| `face` | face language: `lamp` (default), `cutout`, `round`, `pill`, `square`, `human` |
| `bg` | `transparent` for a clear background |
| `scale` | pixel ratio, default `2` |

Example: `?shot=idle&view=head&angle=side&ears=perk&bg=transparent`

## Joints

`window.noddyJoints` holds angle offsets in degrees for J1 (base yaw), J2 (shoulder), J3 (elbow), J4 (wrist pitch) and J5 (neck yaw). Expression presets move only J4 and J5.
