# Introduction
![Screenshot_bmw_m3_e92_s1_ks_nordschleife_11-10-121-14-38-12](https://user-images.githubusercontent.com/64638140/168295155-9ebf82f8-18e9-4104-a3e1-2a79917bbe4b.jpg)
This guide contains useful information to make proper custom careers in Assetto Corsa. All this knowledge has been gathered by the ACICP Team thr
oughout development.

The purpose of this is to render ACICP as open and expandable as possible, following the Assetto Corsa philosophy. I hope this would make life easier for everyone willing to make a custom career event in AC.

The guide won't cover (at least for now) topics relative to cars/track issues (fuel consumptions, AI trajectories...) that are nonetheless useful to make your custom career top-notch. This is because not enough research has been made in order to provide accurate and useful information.

# General advice before starting

## Workflow advice
If you plan to make something extensive, even a single career series with 10+ events, having a good workflow it's crucial. You will be working in an enviroment that is not meant for the end user to fiddle around that much: saving a minute here and there may seem useless, but the total saved time will be huge if you follow some simple steps. **PLEASE NOTE** that said steps are not set in stone, but a result of a trial-and-error process shared so that you won't need to re-invent the wheel. Nonetheless, your desired workflow may vary.

### Ideation
It may sound shallow, but ideating something is the base for everything. If you think of what you want to do WHILE you are doing it, you are exposing yourself to scope creep, burnout, or just not liking the final result.

What do you want to make? How much care do you want to put it? Do you need some research to make it good?

You can surely course correct and subdivide your work to smaller tasks(in fact, ACICP is loosely planned and ideated season by season), but having a general idea of what you want to do is very important.

### Feasibility Study
Let's say you have a wonderful idea for a race: now you need to verify if this idea can be put into the game.

It is good practice to run a test on your event before making it a career. If you are short on time, there's no real need to participate in the event: just let the AI run and see if some problems occour. 

Let's use an example: you want to make a quick race at Imola with the Tatuus FA01. Notice that i'm using Kunos content in this example to point out that problems may occour even with vanilla content.
If you try this, you will find out that the cars will go wide exiting from the Villeneuve chicane, and cause an absolute carnage in the first lap. Why is this?
Whithout going into detail, this happens because the track ideal line was made with other types of cars in mind. The FA01 is just too stiff to hop on the kerb and thus it spins.
There is a way to fix this, but it's not relevant here. What you need to bring home is that this is something you found out BEFORE making a proper career mod, saving you a lot of time. And you didn't even need to actually play!

You can use Quick Drive Presets in Content Manager to save your race settings load them in the future. This also saves a lot of time. Tip: you can make sub-folders into the Quick Drive folder(the one where all presets are saved).

### Implementation
This part will be thouroghly explained in the next sections. At this stage you will have a functioning mod that you can share with others. A functioning mod is though different from a finished mod. You may want to skip some steps in the making of the mod, especially in the UI section. What if you spend 10hours making the perfect shot to use as image for a certain event, and then you decide to scrap said event?

### Testing
I can't stress this enough. Test. Test. TEST.
It's the most stressing part, and also the most time-consuming. But good testing earlier will save you bad feedback later, and there is no chance you will all the problems on your own. Ask for help. Share it with others. Damn, publish it on RaceDepartment and mark it as beta. Whatever you see fit. But please, TEST.

### Deployment
Once your mod is ready, your work is not done. I'm assuming you'd like to publish your creation somewhere, probably RaceDepartment. Reading reviews is a good part making your mod great, as it is basically more testing.