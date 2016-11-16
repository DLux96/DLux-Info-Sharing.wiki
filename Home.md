Welcome to the DLux-Info-Sharing wiki!




## How can we take digital information and represent it in a physical way?



### Who is it for? 

Anyone and everyone
Artists/drawers



### What is it for?

To draw/manipulate pictures and edit and or change them 
physically eventually creating a story with multiple pictures


### When will it be used?

Anytime someone has to get through boredom, or simply has some time to spare


### Why does it need to exist?

It can be a different way for people to create their own
 stories using pictures and images from the real world and change them however they wish.


### Where will it be used?

Anywhere


### How does it work? (Input/Output)
                                        (ORIGINAL IDEA)
Any image is taken from a computer or online (or possible camera addition in the future?) and it is scanned and transferred into a physical manifestation of itself where it can then me moved around and changed by the user, in the end a new picture will be formed and it can then be sent back(digital) or the process repeats with a new image.

# Insights:
Originally my idea was based on the tangible output being wooden blocks or something that the user could literally touch and move with ease after the image was transferred over, almost like the NYU wooden mirror project
[[https://i.ytimg.com/vi/Wb6eFGbwPeA/maxresdefault.jpg]]
Along the way and looking at various other ideas and possibilities online, the idea of using lights and LEDs came across almost like the old lightbright games, and decided that i liked that idea alot more, almost like a big handheld grid.[[http://www.lighthouselogic.com/content/images/2014/Apr/20131022_173137.jpg]]


Materials needed: 126 RGB Led's, 3d model , (raspberry pi / arduino) , (Kinect for moving image?) , 250 ohm resistors,  wiring. 6 24 pin multiplexors

# Evolution Of Idea


As time went on and my idea was tweaked and refined, I decided that the final output of the selected image would be represented by LED lights. After pixelating the image and then scrubbing it in order to find out the resolution, the information would then go through Arduino or raspberry pi, which would then be taken to the LEDs which would be in a grid, the RGB values of the pixilated image would then be represented by the LEDs which in turn would recreate the image as accurately as possible based on those values. The user would then be able to interact with the image through a Kinect sensor and move parts around to create a new image. 

[[https://github.com/DLux96/DLux-Info-Sharing/issues/2]]

My first model of the LED output started with a couple of pieces of paper and cardboard with markers in order to simply get an idea of the dimensions of the grid needed in order to accommodate the amount of LEDs in a ordered fashion. At the time with 240 planned LEDs, it settled into a 20 x 12 grid which I then tried to attach a light and ran a wire through it to get a sense of scale.

The second model used a small cardboard box and lots of pushpins, the idea for this was to get an idea if a box model would work for the grid but also to contain and house the other components such as the Arduino inside it so it would not be visible to the user, as well as a hole in the back of the container for the wiring housed inside to be able to leak out and reach the computer. This model provided the dimensions that I would take to the 3D modeling program which became a 6 by 6 by 4 inch container.

[[https://github.com/DLux96/DLux-Info-Sharing/issues/1]]



##Unfinished Tech Schematic
[[https://github.com/DLux96/DLux-Info-Sharing/issues/3]]

One Multiplex is all wired up, other 5 should be wired in the same way to accommodate all the necessary LEDs.

https://github.com/DLux96/DLux-Info-Sharing/issues/4

More fleshed out schematic without the power, have to find way to power the multiplexors who have a max of 5.5 v depending on how much is on it, while the Arduino only puts out 5 on its own. Possibly add capacitors.


##3D Modeling 

[[https://github.com/DLux96/DLux-Info-Sharing/issues/5]]


##Starting code
[[https://github.com/DLux96/DLux-Info-Sharing/issues/6]]