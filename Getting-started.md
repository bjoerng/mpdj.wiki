# Getting started with mpdj
For now mpdj assumes an instance of mpd is listening at localhost:6600. This will be changed in the future.
By executing mpdj_builder.py you will start the creation of a mpdj-file:
![Empty connection table](https://user-images.githubusercontent.com/2963034/107158066-ec3f3980-6987-11eb-9eb2-e9ad10797905.png)

To do anything meaningful we have to add some song selections to this mpdj. Lets assume we are planning a rock and metal party. So we have to group together some genres into selections. To satisfy all people visiting the great party we want to have time slots for Grunge-, Stoner Rock, Death Metal- an Goth-people. So we have to create selections of each of them. So we have to create the following selections:
* Grunge
* Stoner Rock
* Death Metal
* Goth
Lets add the Grunge selection first. To do this click 'Selections/Add Selection' and the following window will appear:
![Empty selection window](https://user-images.githubusercontent.com/2963034/107158208-da11cb00-6988-11eb-9739-4a674a9f7520.png)

Now we have to put in a name for Grunge selection, this is easy, we call it 'Grunge'. We will put in a minimum duration of 30 seconds in the Textfield (Duration) min field, to make sure, only proper songs will be selected and not those weird interludes. And we want a maximum length of 10 minutes per song, so no one gets bored. To select those grunge songs in your mpd database fill the genre name into the genre field of the table containing the white list criterias. This way all songs with the Genre 'Grunge' will be in the set of this selection. Some of them will be collected, when mpdj decides it's time for some Grunge songs. Now you remember than "We Die Young" by Alice In Chains will be in this selection and you decide that this song is far to dark for your party. So filter it out, by putting this song name together with the band name in one line of the blacklist criteria. If you want to have more white- oder blacklist criterias, just hit the '+' button bellow the table. Afterwards your selection window should look like this:

![Selection window: Grunge](https://user-images.githubusercontent.com/2963034/107158988-bb620300-698d-11eb-903f-85b17942ad40.png)

Just click 'Add' now. Now your have created your first song selection. One song selection alone usually does not make much sense. Lets create the other collections the same way.

Afterwards your mpdj Mainwindow will look like this.
![Our first few selections.](https://user-images.githubusercontent.com/2963034/107159302-5effe300-698f-11eb-9fa7-461a8300c0b9.png)

By now you should have some questions. What is all the fuzz about selections? I just want to listen to music. In which order are this selections played, anyway? This does not make any sense, why don't we just use shuffle and not this stuff I am far to drunk for? Please bear with me here ;).

We will connect this selections, now. Selections which are connected will be enqueued one after another. We will connect the collections now by setting the cell stand for the connection from 0 to 1. So this collections will be connected. We want to connect:
* Grunge to Stoner Rock
* Grunge to Goth
* Goth to Death Metal
* Death Metal to Stoner
This does not make sense, this is an example. This is how your window will look like:

![Our first connections](https://user-images.githubusercontent.com/2963034/107159550-1d703780-6991-11eb-9b37-d58784ff9fc2.png)

So after Grunge only Stoner Rock and Goth will be possible, after Goth only Death Metal and Grunge, after Stoner Rock only Death Metal and Grunge... you get the trick. If you choose the selections and connections in a smart way, you will get a certain kind of flow in your playlist, almost like a DJ is putting the songs in order.

But how the fudge do you use this fancy thing now to play any music? At the moment I only created a graph and graphs are boring maths.

Save your newly created mpdj to a file, for example 'best_party_ever.mpdj'. When you did this, run:

mpdj_runner.py -A localhost -p 6600 -f best_party_ever.mpdj 

assuming your mpd listens on localhost:6600. mpdj will handle the rest for you. Now your party will be great ;)

This still does not make any sense to me, why the hassle with so little collections?
Well....
![Big church](https://user-images.githubusercontent.com/2963034/107157704-e7798600-6985-11eb-9e7f-2943522d4562.jpg)

