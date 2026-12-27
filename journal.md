Made by: @iamalive
Repository link: https://github.com/Ckacha/reggie
Total hours so far: 15

- [x] I have a 3D printer or will be getting one before March 21st
    pensive...

## 12/21: Basic Printer Research and harassing people || 2 Hours

Alright final year at Hack Club might as well go do stuff I've always put off!

Just look about a hour to go look around the infill website/find resources to help build a 3d printer

For now the goal is to finish the design by ~Jan 7th and get the printer printing by ~Feb 20

after enough time wathcing related youtube videos I think I'm going to go with a bed slinger that has a focus on carriability/being able to be easily movable without having to break down the machine at all. 

i dont know enough about power consumption but I might have an idea to get this thing running off of a usb c power supply....

(oh also i spent like 30 minutes messaging max and raygen about advice for this ty guysssss <3 )

Here's a basic draft drawing I had, made it with my trackpad because im out of home and without a drawing pad </3

![printer idea](public/printer%20idea.png)

---

# 12/22: Basic bom and figuring how to make this thing || 2 Hours

ok i was basically spitting random stuff yesterday and don't really know if this thing can work...

and so i was talking to claude gpt and gemini to figure it out!!! yayyyyy we love ai 

Here will be the general sizes/limits of this printer:
- **Print area:** 256 x 256 x 256 mm [i havve extra bambu lab a1 print beds]
- **Standing size:** about 500 x 500 x 425 mm [Should be somewhat similar to an a1 mini's size]
- **Folded size:** about 500 x 500 x 100 mm [rough estimate for now?]

Also made a basic bom with different reccomended parts & whatnot
Did lots of research on the different types of devices but for the time being I think the best way will be to just go part by part and modify the bom and structure of the project as it develops

Check out the ![bom](BOM.csv) here :p

I don't have vendors yet but I think I might be able to make this thing cheaper than normal since I already have a bunch of items like a rasp pi + nema motors etc

# 12/24: ONSHAPEEEEEEEEEEE || 5 hours

ok so basic smaller steps is the key ok 

And so today i worked on the basic frame of the printer and figured out the more specifc dimensions on how im going to be making this thing

oh I'm also using this project to learn about using onshape instead of fusion360 given the current circumstances and all the other hardware people wound me (tanuki) saying its better 

which it might be?? Idk im still getting used to it but its pretty cool especially with the frame feature that i can use to make linear rails really easily

here's what I was able to get to by the end of today!

![work done](public/12.24.png)

Basic frame + bed done, tmrw uhhhh probably doing screw inserts into this thing and getting a basic vertical frame done too

# 12/26 mor onshapeeeeee!!!! yayy || 6 hours

ok things got done today great i am being productive

first of all i got my nema 17 motor into the bed along with the belt that is going to move the bed, didn't put in the screws yet butttttttt honestly i might be too lazy idk we'll see. 

oh also the corner brackets so the linear rails stay connected, the motor mount, the pulley, and the wheel + bracket on the other end. The belt was clipping into the bed plate too so i had to shrink the plate down to 224mm from 244mm 

Got the basic mount for the hotend + parts to connect it to the base frame too - for now it's just two posts with a bar across the top, and the hinges at the bottom are there so the whole thing can fold down flat to around the same height as the bed

then i added the belt clamp, which is what actually connects the belt to the bed so it moves

![belt](public/belt.png)

last thing was the two lift motors under the hinges, those are for moving the hotend up and down

tmrw's goal will be to get the lead screws in so the hotend can go up/down + the screws for the other parts!

here's the updated thing so far!

![printer](public/12.26.png)