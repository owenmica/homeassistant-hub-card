# Home Hub Card

A wall-tablet card for Home Assistant: an illustrated sleep screen that follows the time of day, the weather and the season, and a dashboard for energy, climate, lights and the garage.

Scenes: Dingli cliffs (default), Halloween (classic and moonlit), Christmas and Carnival. Every scene comes in morning, midday, sunset and night versions, each in sunny, cloudy, rain and windy weather.

```yaml
type: custom:home-hub-card
person: person.me
battery: sensor.battery_soc
climate:
  - entity: climate.living_room
    name: Living Room
lights:
  - entity: light.living_room
    name: Living Room
garage: cover.garage
```

## Tasks

A "Tasks" row of tiles for repeat jobs, such as feeding a pet or watering plants. Each tile shows whether the job is done for now, when it was last done and by whom. Its button only shows while the job is not done: tap it once to arm it, then tap again within 4 seconds to confirm. That runs the task's script, or ticks the item off a to-do list.

```yaml
tasks:
  - name: Feed the dog
    done: binary_sensor.dog_fed            # done while "on" (default)
    script: script.dog_fed                 # run on confirm
    time: input_datetime.dog_last_fed      # optional: shows "07:40"
    by: input_text.dog_fed_by              # optional: shows who
    button: Fed                            # optional button text (default "Done")
  - name: Plants
    done: input_boolean.plants_need_water
    done_state: "off"                      # done while this entity is "off"
    todo: todo.chores                      # or tick a to-do item instead of a script
    item: Water the plants
    time: input_datetime.plants_watered    # date-only helpers show the day
```

### To-do tiles

Since 1.15 a task or `todo_tasks` can take a `group: Name`. Its items then sit behind one tile with that name, amber while anything is waiting and green when all is done. The list shows waiting items first (mark done or silence), then silenced or later ones, then finished ones with the next date. Give a grouped task the matching to-do `item` to show its next date and allow silencing. `todo_tasks` also takes `exclude: ['Water ']`, and `snooze_prefix: 'Buy '` with `snooze_button: Bought` to change those items' button. Silencing adds `[silent until DATE]` to the item's description; a `[done DATE]` note there is shown as "Last done".

Show a tile for each open item on a to-do list, next to the other tasks. Its button ticks the item off (two taps).

```yaml
todo_tasks:
  entity: todo.shopping
  prefix: "Buy "          # optional: only items starting with this
  button: Bought          # optional button text (default "Done")
```

An item ending in brackets, such as `Buy 2 x AAA (Hallway sensor)`, shows the bracketed part on a second line.

## Alerts

One red tile appears at the top of the dashboard while any alert is active and disappears when all are resolved. Tap it to see the list.

Give an alert a `snooze: input_datetime.…` helper (date and time) to get "Silence 2 days / 3 days" buttons in that list. The alert stays hidden until that time. Change the choices with `snooze_days: [1, 7]`.

```yaml
alerts:
  - entity: binary_sensor.water_leak      # active while "on" (default)
    name: Water leak
    text: Under the sink
  - entity: sensor.filter_life            # numeric: below / above
    name: Purifier filter
    below: 6
  - entity: sensor.dishwasher_state       # one state or a list
    name: Dishwasher
    state: finished
  - entity: event.backup                  # match an attribute instead of the state
    attribute: event_type
    state: failed
    name: Backup failed
  - entity: camera.garage                 # active while unavailable
    name: Garage camera
    unavailable: true
```

## Pausing a light's automation

Give a light a `pause` helper (an `input_boolean`) when an automation switches it on by itself. The tile shows "Off · paused" while it is on, and the light's sheet gets an Automatic / Paused choice. The card only flips the helper; your automation decides what a pause means.

```yaml
lights:
  - entity: light.terrace
    name: Terrace lights
    timer: timer.terrace_off_timer
    pause: input_boolean.terrace_lights_auto_paused
```

## Hot tub start and rest temperatures

`start_temp` and `rest_temp` on a spa climate entry are shown on its Start and Rest buttons. Each can be a number or an entity whose state is the temperature, so the label follows a helper your scripts use:

```yaml
climate:
  - entity: climate.spa
    spa: true
    start_script: script.spa_start
    rest_script: script.spa_rest
    start_temp: 34
    rest_temp: input_number.spa_rest_temperature
```
