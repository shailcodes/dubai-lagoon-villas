# Pseudocode

The whole visit to SAQR, from the loading sign to the booking, written down like code. It is **not** the source code. It is shortened, it does not run, and it only says **what** happens, not how it is built.

The ideas behind it are explained in [the logic](logic.md).

## Words used here

| Word | Meaning |
|---|---|
| `WHEN` | this starts when something happens |
| `WHILE` | this goes on for as long as it is true |
| `IF` / `ELSE` | a choice between two ways |
| `FOR EACH` | once for every thing in a list |
| `DO name()` | a step that is used in more than one place |
| `//` | a note for the reader |

## The parts

1. [Arriving](#1-arriving)
2. [The flight](#2-the-flight)
3. [The plots](#3-the-plots)
4. [The empty plot](#4-the-empty-plot)
5. [Four villas](#5-four-villas)
6. [The rooms](#6-the-rooms)
7. [The map](#7-the-map)
8. [The sunset](#8-the-sunset)
9. [The booking](#9-the-booking)
10. [Day and night](#10-day-and-night)
11. [The falcons](#11-the-falcons)
12. [Phones, slow devices, less motion](#12-phones-slow-devices-less-motion)

---

## What every part can see

```text
visit
    place      how far the page has been scrolled
    plot       the plot that is picked, 14 at the beginning
    villa      the villa for the booking, Duna at the beginning
    night      yes or no
    guest      the name from the form, empty at first

stations, in this order
    the air, the empty plot, Terra, Halo, Qamar, Duna,
    living room, kitchen, main suite, sky lounge,
    the sunset, the villa from the water
```

<sub>Used by all parts</sub>

---

## 1. Arriving

```text
DO arrive()
    show a still picture of the lagoon and the headline
    lay the loading sign over it: an outline of a falcon and a number
    hold the page

    WHILE the lagoon is loading
        fill the falcon with colour
        count the number up, never down

    WHEN the lagoon is ready OR loading has failed
        IF it is ready    put the real lagoon in place of the picture
        ELSE              keep the picture
        take the sign away
        let the page scroll
```

<sub>Next: [2. The flight](#2-the-flight) · Prompt: [The loading sign](prompts.md#3-the-loading-sign) · Logic: [Always something to see](logic.md#12-always-something-to-see)</sub>

---

## 2. The flight

```text
WHILE the visitor scrolls
    find the moment of the flight that belongs to visit.place
    put the camera there, softly

    FOR EACH block of text
        fade it in when its station is near
        fade it out when the station is passed

WHEN a name in the menu is pressed
    fly to its station: lagoon, residences, majlis or sunset
```

<sub>Before: [1](#1-arriving) · Goes on until the end · Prompt: [The idea](prompts.md#1-the-idea) · Logic: [The scroll is the film reel](logic.md#1-the-scroll-is-the-film-reel)</sub>

---

## 3. The plots

```text
FOR EACH open plot
    keep its number above it, wherever the camera goes

WHEN a number is pressed
    visit.plot = this one
    turn its number gold and light up its ground
    fill the card: picture, place, size, view
    IF it is plot 14    offer "Go to the plot"
    ELSE                offer "Ask about this plot"

WHEN "Go to the plot" is pressed
    fly down to the water      // part 4
WHEN "Ask about this plot" is pressed
    openForm(a question)       // part 9
```

<sub>Before: [2](#2-the-flight) · Next: [4. The empty plot](#4-the-empty-plot) · Prompt: [Over the lagoon](prompts.md#4-over-the-lagoon) · Logic: [Numbers that stick to the ground](logic.md#3-numbers-that-stick-to-the-ground)</sub>

---

## 4. The empty plot

```text
the camera arrives low over the water and stands still
in front of it: a hedge, a gate, and sand between them

show "Choose your style"
show four small pictures in the shape of an arch, one for each villa
```

<sub>Before: [3](#3-the-plots) · Next: [5. Four villas](#5-four-villas) · Prompt: [The way down](prompts.md#5-the-way-down)</sub>

---

## 5. Four villas

```text
villas = Terra, Halo, Qamar, Duna

WHEN the visitor reaches the station of a villa
    IF it is still loading    say "On its way" and wait for it
    let the old villa sink
    let the new one rise, with its garden and its pool
    show its name, one line about it, bedrooms, size and pool
    mark its small picture
    hold the page for half a second

WHEN a small picture is pressed
    go to this villa at once

WHEN "Step inside" is pressed      // only Duna has this button
    fly through the glass into the living room
```

<sub>Before: [4](#4-the-empty-plot) · Next: [6. The rooms](#6-the-rooms) · Prompts: [Changing the villas](prompts.md#6-changing-the-villas), [Terra, Halo and Qamar](prompts.md#7-terra-halo-and-qamar), [Duna](prompts.md#8-duna) · Logic: [One plot, four villas](logic.md#4-one-plot-four-villas), [Nobody is rushed past a villa](logic.md#5-nobody-is-rushed-past-a-villa)</sub>

---

## 6. The rooms

```text
WHILE the visitor scrolls through Duna
    ground floor    living room, then the kitchen
    leave through the glass and rise along the front of the house
    first floor     main suite
    leave and rise once more
    top floor       sky lounge, with a button to book

    IF the camera is in the middle of a room
        show its name, one line and the map
    ELSE
        show the room alone
```

<sub>Before: [5](#5-four-villas) · Next: [8. The sunset](#8-the-sunset) · Together with: [7. The map](#7-the-map) · Prompts: [The ground floor](prompts.md#9-the-ground-floor), [Up to the roof](prompts.md#10-up-to-the-roof)</sub>

---

## 7. The map

```text
WHILE the map is open
    show the plan of this floor
    put a dot where the camera is
    turn the dot in the direction of the view
    mark the name of the room

WHEN another room OR another floor is pressed
    fly there
```

<sub>Used in: [6](#6-the-rooms) · Prompt: [The map](prompts.md#11-the-map) · Logic: [A map that knows where you look](logic.md#6-a-map-that-knows-where-you-look)</sub>

---

## 8. The sunset

```text
leave the lounge and fly out over the lagoon
turn towards the end of the water

IF visit.night    the moon stands there, with a line about the moon
ELSE              the sun stands there, with a line about the sun

WHILE the camera looks away from the plot
    put the chosen villa on it      // nobody sees the change

turn back and show the villa from the water
```

<sub>Before: [6](#6-the-rooms) · Next: [9. The booking](#9-the-booking) · Prompt: [The sunset](prompts.md#12-the-sunset)</sub>

---

## 9. The booking

```text
DO openForm(kind)
    hold the page and dim the scene
    IF kind is a booking     ask for villa, name, email, and a phone number if they like
    IF kind is a question    ask for the same without the villa

WHEN another villa is chosen in the form
    visit.villa = this one
    IF the view from the water is on the screen    change the villa there

WHEN the form is sent
    IF something went wrong    say so and keep the answers
    ELSE IF it was a question  say thank you in the form
    ELSE
        visit.guest = the name
        close the form and fly to the last view
        thank the guest by name

WHEN "Start again" is pressed
    forget the guest and go back to the air
```

<sub>Called by: [3](#3-the-plots), [6](#6-the-rooms), [8](#8-the-sunset) · Prompt: [The booking](prompts.md#13-the-booking) · Logic: [The choice stays in the picture](logic.md#11-the-choice-stays-in-the-picture)</sub>

---

## 10. Day and night

```text
WHEN "Night mode" is pressed
    visit.night = yes
    in about one and a half seconds
        let the pink sky turn dark blue
        cool down everything outside
        light some windows of the houses and the skyline
        let the villa shine on its own garden
        leave the rooms as they are
    the button now says "Day mode"

WHEN "Day mode" is pressed
    bring the warm light back, just as slowly
```

<sub>Possible in every part · Prompt: [Night](prompts.md#14-night) · Logic: [Night without a second world](logic.md#8-night-without-a-second-world), [Light that spills into the garden](logic.md#9-light-that-spills-into-the-garden)</sub>

---

## 11. The falcons

```text
three falcons circle over the lagoon, each on its own ring

IF the view is from high above    draw them larger
ELSE                              draw them in their real size

WHEN the visitor moves between Halo and Qamar
    send one falcon across the sky
    then let it return to its ring
```

<sub>Together with: [2](#2-the-flight), [5](#5-four-villas) · Prompt: [The falcons](prompts.md#15-the-falcons) · Logic: [Falcons that can be seen](logic.md#10-falcons-that-can-be-seen)</sub>

---

## 12. Phones, slow devices, less motion

```text
IF the screen is tall and narrow
    see less of the width, so that a villa does not become tiny
    turn the view a little more in the rooms
    put the texts and cards at the bottom
    use smaller pictures

IF the device stays slow for some seconds
    draw a little softer

IF the visitor asked the device for less motion
    show the stations as still views, without the flight

IF one 3D part fails
    leave it out and go on
```

<sub>Changes all parts · Logic: [Always something to see](logic.md#12-always-something-to-see)</sub>
