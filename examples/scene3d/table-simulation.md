# Vibrating table: one work cycle
A simulation block: press Simulate, drag the timeline, change the speed, or comment on any moment. Motion is illustrative.

```simulation
{
 "title": "Vibrating table, one cycle",
 "model": "table.glb",
 "environment": {"ground": 0, "size": 3000, "grid": 250},
 "joints": {
  "lift": {"type": "slide", "axis": [0, 0, 1], "bodies": ["Table", "Motor"]},
  "tilt": {"type": "revolute", "axis": [1, 0, 0], "origin": [0, 0, 150], "bodies": ["Table", "Motor"]}
 },
 "phases": [
  {"title": "At rest", "text": "The table sits on its four springs.", "dur": 1, "hold": 1, "readout": {"Lift (mm)": 0, "Tilt (deg)": 0}},
  {"title": "Loading", "text": "The board is pushed on and the table tilts a little.", "dur": 2, "hold": 1, "joints": {"tilt": 4}, "readout": {"Lift (mm)": 0, "Tilt (deg)": 4}},
  {"title": "Raised", "text": "The table rises and levels out.", "dur": 2, "hold": 1, "joints": {"lift": 40, "tilt": 0}, "readout": {"Lift (mm)": 40, "Tilt (deg)": 0}},
  {"title": "Back down", "text": "End of the cycle.", "dur": 2, "hold": 1, "joints": {"lift": 0}, "readout": {"Lift (mm)": 0, "Tilt (deg)": 0}}
 ]
}
```
