# From one box to two moves

[Return to the loader](../README.md)

The Python script and ESP32 sketch preserve a development version. For a first look, read the functions below. The main script opens a serial port and issues real motion commands.

| Step | Where to look | What happens |
| --- | --- | --- |
| Choose cells | `code.py` · `greedy_initial_placement` | Sort cells by distance from the center and assign heavier masses first. The sample input is already in descending order. |
| Score a layout | `calculate_center_of_mass` and `calculate_error` | Multiply each coordinate by its mass, sum the products and divide by total mass. The error is the squared distance to (2.5, 2) in grid units. Take its square root and multiply by 68.75 mm to obtain the modeled offset. |
| Search | `simulated_annealing` | Swap two assignments. The search can accept a worse move early on and remembers the best layout seen. |
| Send moves | `send_command` | Send G28 to home, then G0 commands for pickup and placement over serial. Each grid unit represents 68.75 mm. |
| Move the carriage | `moving_with_g_code.ino` · `processGCode`, `moveToXY`, `object_catch` | Convert the target into motor motion and alternate between gripping and releasing. |

## A limit I found in the saved code

For the last row, the planner asks for 7.5 × 68.75 = 515.625 mm of travel along Y. The controller caps Y at 500 mm. That leaves a 15.625 mm difference before any mechanical error enters the picture.

The calculated center offset describes a proposed layout. Measuring the actual placement error would require recording the final position of each box. The hardware clip shows an unloaded run.

The homing loops use opposite motor signs for X and equal signs for Y. The written transform in moveToXY() implies the reverse. The archived Python script can wait indefinitely for a controller reply. The original hardware is no longer assembled, so these discrepancies cannot be resolved from this snapshot alone.

See the [build record](build.md) for the input-order assumption and the controller revisions.
