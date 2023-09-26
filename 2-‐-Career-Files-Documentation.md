This section is intended to be as a collection of everything we know about the inner workings of career files. This includes describing career files as the developers intended but we will also play with the notion that in AC **almost every parseable instruction in the .ini files is valid**. Some do break the game, but others can be exploited and we will go in depth of the dos and dont's, and why you would actually want to mess around with the code to make an interesting mod.

I will show the BTCC series from ACCP as an example so that you can check yourself what is written there.

## **Folder hierarchy**
> series_name
> > * preview.png
> > * start.png
> > * series.ini
> > * opponents.ini
> > * eventx
> > > event.ini

## **Series.ini**
This file contains all the general information about the serie and some information on how to show the events.

### [SERIES]

Under this tag there are the main information of the series.


`CODE` should be an abbreviation of the series name. There is no real requirement for this value, but usually short text work better as this is shown in the UI.


`NAME` is the proper name of the series. Again, no real requirements, and you can use longer texts. Very long texts (30+ characters) get chopped off in the career page icon.

![B1](https://user-images.githubusercontent.com/64638140/180612948-e197e4af-d977-456f-a530-0f722dacb3d4.png)


`DESCRIPTION` is the text shown on the "start" page of the series. The start page of the series shows up when you first click on it, or everytime you click the "i" that appears when you hover on the career image icon. This can contain very large texts.

![immagine](https://user-images.githubusercontent.com/64638140/180613029-84d438d5-dc82-40f4-af5e-b57e6edd0b3e.png)

`REQUIRES` defines the series that the player needs to win before unlocking this one. You must use folder names, separated by a comma. For example, `REQUIRES=seriesx104,seriesx101` means that CLIO CUP and LICENSE R are required.


`REQUIRESANY` changes the way the previous instruction is read. 0 means AND, 1 means OR.
Using the previous example, `REQUIRESANY=0` means that you need to complete both series in order to unlock the selected one; `REQUIRESANY=1` means that the game will only check if you completed one of the two required series.


`POINTS` sets the points assignment. Example: `POINTS=25,18,15,12,10,8,6,4,2,1` will tell the game to assign 25 point for the first place in every race, 18 for the second place and so on. Please note that this is relevant only if the series is a championship, more on that later.


`MODEL` is not really relevant. In some vanilla files this attribute is described as it follows:

"_if this is present then the standings table in championship mode displays the player's car model as well_"

leaving it blank would not make any difference though, at least in the CM launcher.


### [GOALS]

Here you can change the series type, that we will call as follows:

* **Championship**: As you would expect, your finishing position will determine your points assignment from the `POINTS` attribute, and you complete the series by reaching a certain position or a certain points cap, depending on other attributes. It is highly suggested from the UI to play the events in sequence, but by double-clicking you can actually play any event you want (without getting points from past events of course).
* **Event-based**: In each event you can grab some medals that make you complete the series. There's no incentive to play events in sequence, but vanilla UI descriptions sometimes suggest some continuity (for example, you could find event descriptions like "you did well in the previous race...").


There's no explicit declaration of the series type, but by filling some attributes and leaving others blank the launcher automatically detects the what it's dealing with. If all attributes are filled, the "last instruction" rule is in effect.


**Championship attributes**: Fill one of these to make your serie a championship.

`POINTS` sets the minimum points required to win. By using this you can technically complete a serie without competing in each event.

`RANKING` sets the minimum standings position required to win the serie.


**Event-based attributes**: Fill them all in if you want an event-based serie.

`TIERX` is the amount of required "X" metals to win the serie, 1 being bronze, 2 being silver and 3 being gold. Here's an example:

`TIER1=3`
`TIER2=2`
`TIER3=1`

This will tell the game that the player will need 3 bronze medals, 2 silver medals and a golden one to win.

## **Opponents.ini**
This file is used as a better alternative than specifiying vehicle opponents on each event when they race in all events, such as with championships. The syntax is basically the same you use on event.ini but with the `[AIX]` tag instead of `[CAR_X]`

Here's an example of opponent:

![immagine](https://user-images.githubusercontent.com/64638140/235297216-dda09317-e540-412e-accd-375f397cac96.png)

I'll let you fiddle around with the values, as they are pretty straightforward and can be generated with Content Manager. Please note that for some reason ballast and restrictor values are not read when they are in a career file. I'm not really sure if this is a bug, but further research on this is required, as unlocking these two values would improve balancing a lot.

Opponents.ini is straight out necessary when you are creating a championship, otherwise the game won't keep track of points assignment. You can use this file with an event-based series as well. In fact, when firing up an event with opponents declaration on both files, the end result is the following:
* opponents.ini opponents are loaded;
* if event.ini declares some opponent with the same id as one in the opponents.ini file (e.g. `AI5` and `CAR_5`), they are replaced;
* if event.ini declares some new opponent, they are added to the grid.

Here are some examples to help you understand better the last two points.

**CASE 1:** let's say that you want Gordon Shedden to be extra careful for the third round of the BTCC series. In that case, all you need to do is to go to the event3 folder, and add to the event.ini file the following block of code:

![immagine](https://user-images.githubusercontent.com/64638140/235298409-bd360d57-4fb4-4b61-b207-15cce2ac114f.png)

You can of course do this with every value, so opponents could ideally change car mid championship, use a different skin for a specific race, or be stronger on a certain track etc.

**CASE 2:** suppose that Shedden's evil twin also shows up at Thruxton as a guest driver. Well, this is no further effort that doing the same thing as before but using the tag `CAR_18` and updating the number in the `CARS` value of the event.ini file. Simple as that! He won't be counted in the standings, but if Shedden's twin gets to points the grid is deprived of every point he brings home.

Another way to achieve the same result is to put a new opponent into opponents.ini and then changing the `CARS` value in every event they compete. This is useful if you want to keep track of the points taken by drivers that don't race in all rounds, but this approach has some limitations.

Let's say you put Shedden 2 and Shedden 3 into opponents.ini with the tags `AI18` and `AI19`, respectively; if you want to make Shedden 2 race on round 3, just increase by one the `CARS` value of the event.ini file. If you want to make both Shedden clones, you do the same thing (but you increase by two of course). If you want to make Shedden 3 race but not shedden 2, there's no way to do that apart from switching them in the order of the opponents.ini file (So that Shedden 2 becomes `AI19` and Shedden 3 gets the `AI18` tag). At that point, though, you won't be able to put Shedden 2 on track without having Shedden 3 as well.

## **Event.ini**
This is the heart of each race, where everything about launching the game. In fact, it's pretty similar to the race.ini file we talked about in the [quick guide](https://github.com/ZArk749/Carriera-Plus/wiki/1-%E2%80%90-Career-Modding-Quick-Guide#step-2---exploiting-content-manager).
### [EVENT]
`NAME` 