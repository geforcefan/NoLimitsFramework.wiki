### Introduction

Well guys, this might be the most irritating part of low level ***NolimitsCoaster*** scripting.
For me, I hated these 1000 lined codes, just for coding the block things for my coasters. So, I separated the whole things and made abstract classes for the blocks. This will reduce your code, well, to few lines of code, if you want basic block scripting. Also complex block scripts will be approachable with less lines of codes. Due ***NoLimitsFramework*** has still the beta status, only few block scripts are implemented yet. So lets have an overview of what is possible for getting started with block scripting.

### Preparing our Coaster

If you read the wiki entry about how to getting started, you might know that I am gonna use the ***ExpeditionGeforce*** term for my coaster as an example.

Create a ***Station***, a ***Lift*** and two ***brakes*** and close your circuit. Switch to ***scripted mode*** (hint: Coaster Properties, Mode, Operation Mode, scripted).

You need to label your station, your lift and your brakes. Just let us call them

* Station
* Lift 
* Brake1
* Brake2

For label your station, lift, etc. you have to double click on your section in the NoLimits Editor and fill the field Name.

For these section, there are 3 classes available at the moment. You will find an overview of those classes inside 