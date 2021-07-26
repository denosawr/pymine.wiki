**The wiki is incomplete; your best source for now is probably the Minecraft Wiki, or emailing Ollie.**

Commands (check the Minecraft Wiki for usage):
```
clone
executeasother
fill
replace
give
kill
removeblock
say
setblock
summon
testforblock
testforblocks
timeset
teleport
weather
```

Event handlers:
```
wait_for_player_movement(x, y, z, radius) (all optional)
wait_for_block_broken(coordinates, timeout)
```

Other behind-the-scenes commands:
```
(async_)execute_command(command, catch_errors)
(async_)execute_commands_simultaneously(commands, catch_errors)
(async_)wait_for_event(event_name, filter_func, timeout)
```