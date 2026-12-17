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

## Alerts

One red tile appears at the top of the dashboard while any alert is active and disappears when all are resolved. Tap it to see the list.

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
