# Introduction
![Screenshot_bmw_m3_e92_s1_ks_nordschleife_11-10-121-14-38-12](https://user-images.githubusercontent.com/64638140/168295155-9ebf82f8-18e9-4104-a3e1-2a79917bbe4b.jpg)
This guide contains useful information that will help you make a career mod in Assetto Corsa. All this knowledge has been gathered by the Carriera Plus Team throughout development. The purpose of this is to render ACCP as open and expandable as possible, following the Assetto Corsa philosophy. 

The guide won't cover (at least for now) topics that are related to cars/track issues (fuel consumptions, AI trajectories...) that are nonetheless useful to make your custom career top-notch. This is because not enough research has been made in order to provide accurate and useful information.

## Why career modding?
The most obvious reason is of course progression. You can make serieses unlockable only if a previous championship is won, for example. This progress gets saved in the game itself.
The true potential of career modding, though, is low-level development. You can avoid coding almost completely, but if you choose to do otherwise you can exploit the syntax to create new behaviours for the game. A great example is the ability to change car mid-championship: let's say you are creating a championship in which teams upgrade their cars throughout the season (i.e. stock, s1, s2...). This can be implemented by hardcoding a different car in the right .ini files, and it's something no custom championship or CM preset can achieve this easily. We will thoroughly explore syntax exploitation in the appropriate section.


# General advice before starting

As previously stated, you will need to code a little. This means working in an enviroment that was not meant for the end user to fiddle around with. Following some simple rules will save you a lot of time. **PLEASE NOTE** that the following rules are a result of a trial-and-error process and your desired workflow may be different.

## Planning, implementation and testing
This may as well apply to every aspect of life: you need to have a general idea of what kind of mod you want to make. ACCP itself is loosely planned, but some planning is necessary. Even launching a normal AC race that recreates your idea can catch serious issues early on. There's no real need to participate in the event: just let the AI run and see if some problems occour. 

Let's use an example: you want to make a quick race at Imola with the Tatuus FA01, with 100% AI and aggression. I'm using Kunos content in this example to point out that problems occour even with vanilla content.
If you try this, you will find out that the cars will go wide exiting from the Villeneuve chicane if they try to overtake. There is a way to fix this by simply lowering aggression, but the lesson here is that you catched an issue and you are able to adjust it without the need to actually play!

When you are satisfied with your race, use Quick Drive Presets in Content Manager to save your race settings and load them in the future. This also saves a lot of time.

Once all of that is out of the way, you can create your career mod quite easily. As a general advice, work on the UI component last. What if you spend 10hours making the perfect image for a certain event, and then you decide to scrap said event because it wasn't particularly fun?

Focus on testing the core content. This is the most time-consuming phase, but it will make sure your mod works and you actually want to play with it. Also keep in mind that there is no chance you will find all the problems on your own. You may want to share your content with others.


## Getting some quality content
I recommend [Girellu's wiki](https://github.com/archibaldmilton/Girellu/wiki/List-of-Assetto-Mods) in order to discern good mods from bad mods at a glance. It doesn't keep track of everything of course, and as a matter of fact Carriera Plus uses some content from the "naughty list" for various reasons. It is nonetheless a good reference to understand why you shouldn't use that shady, encrypted car with funny physics.

[This spreadsheet](https://docs.google.com/spreadsheets/d/1UcjQGfjGOAzGPf2VqraRgZsKHmZiTqWJmrnMHHh323A/edit?usp=drivesdk) contains a list of basically every Assetto Corsa track known to man. So if you are trying to recreate that 1965 niche race nobody knows about, you may find your luck there. Maybe cross-reference what you find there with Girellu's wiki. Please.

# Making your first career mod
This section aims to get a career event done real quick to familiarize with some of the peculiarities of the process. In fact, the quickest method available is to exploit the game itself and make it do the boring work.

## Step 1 - Skeleton

This is simple: you can download the base career template [here](https://github.com/ZArk749/Carriera-Plus/releases/download/Toolkit/BASE.TEMPLATE.zip). Next up, put it in this directory:

`\assettocorsa\content\career\`

![A](https://user-images.githubusercontent.com/64638140/172592017-d74a2841-cb4a-4d3e-a089-9a5bc9d2eaad.png)

Inside, you will find a `event1` folder and a `series.ini` file. Open the latter and fill it up following the commented instructions.
For this guide, I will create a single event series that can be beaten with a gold medal:

![series.ini](https://user-images.githubusercontent.com/64638140/172594666-82d56653-ddd2-4a24-b98e-6591b3742816.png)

P.S. Notepad++ is highly recommended.

## Step 2 - Exploiting Content Manager
You may know that Assetto Corsa is divided into two different programs: the launcher and the actual game. The job of the launcher is to set up the .ini files that the game will read to set up your race configuration as well as graphics, controls et cetera. Content Manager does the same work and then boots the game, and in this section we will scoop the `race.ini` file that will be kindly compiled by CM.
![B](https://user-images.githubusercontent.com/64638140/172593962-b3b07bfb-c43b-4f31-b992-742c3de0cae4.png)
After you follow the instructions in the picture, CM will create a `race.ini` file into this directory:

`This PC\Documents\Assetto Corsa\cfg`

Open the file, then go back to

`\assettocorsa\content\career\event1`

and open `event.ini`.

![C](https://user-images.githubusercontent.com/64638140/172595425-e9002b28-3781-4c52-a719-ee326a011159.png)

I made some comments to `event.ini` hoping you can understand best what every instruction means and how to fill it.
Other than that, for this guide you only need these notions:
* Every `[TAG]` type that is present both in `race.ini` and `event.ini` must be copied to `event.ini`. For example, the `[RACE]` tag is present on both files so you can copy the content from `race.ini` onto `event.ini`
* Depending on your type of event, `race.ini` may have more than one `[SESSION_X]` tag. Copy each one of them to `event.ini`
* If you set up some opponents for your event, you will need to copy every `[CAR_X]` tag to the event file. For some reason (probably parallelization) CM doesn't put them in order, but you can dump them at the end of the file to keep your .ini nice and tidy. Please note that this is not the only way to do this. In fact we will see other ways to set up opponents, but this is the most immediate method and it will work for every situation.

## Step 3 - Testing it out
You need to rename the `BASE TEMPLATE` folder to make it recognizable by the launcher/CM. This could have been done earlier, but since not all files were properly filled in, some error messages would show up and get you scared. Plus, editing .ini files while CM is open may lead to crashes. This is something we will get more in depth in other sections.

The naming convention is quite straightforward: you need to put the prefix

`series`

onto your folder name. Other than that, everything is permitted (within folder naming limitations). You may want to come up with your own naming convention to get a specific order. For example, ACCP series are named seriesx_1** so that ACCP events appear on the right side of the vanilla career events.

For this example, we will rename the folder

`seriesy_BASE TEMPLATE`

After you renamed the folder, it should appear on the CM Career window:

![Career Icon](https://user-images.githubusercontent.com/64638140/172606041-e7ce9d27-6eaa-4f30-82e7-721e9da223c0.png)

Note that we did not put any preview pictures, so this square will stay blank. We will enhance this series in the next section.

You have now made a working career mod! You can test it out to check if everything is to your liking. In the next section, we will go more in-depth and understand better how to make a proper career mod.

# Going under the hood

Now that you have your working career mod, you can actually fiddle around with the code that make it work. This section is based on the core notion that in AC **almost every parseable instruction in the .ini files is valid**. Some do break the game, but others can be exploited and we will go in depth of the dos and dont's, and why you would actually want to mess around with the code to make an interesting mod.

I will show the BTCC series from ACCP as an example so that you can check yourself what is written there.

**FOLDER HIERARCHY:**
> series_name
> > * preview.png
> > * start.png
> > * series.ini
> > * opponents.ini
> > * eventx
> > * > event.ini

## Series.ini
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

## Opponents.ini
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