## Part Two - Brute Force (0(n^2))
With the knowledge I gained from the hours of googling I could create my first version:

![Screenshot_2](https://github.com/Martin-Iliev/Verlet-Integration-Collision-Detection/assets/89903727/bb5b9314-ae2d-43f2-9e87-6d525dd7f50e)

And this worked quite well! I am basically half way to my simulation! (NOT)

The next few days were spent trial and erroring my way into what appeared to be working collision detection (sadly? I do not have images of the horrors):

![Screenshot_3](https://github.com/Martin-Iliev/Verlet-Integration-Collision-Detection/assets/89903727/29d64bfa-585d-4650-8ca2-447ad52a6f75)

This works quite well up until about 50 objects where things start melting into each other (and I start crying).

I used OBS to record a video and check how many objects were needed for the simulation to start miscalculating and I save the average of 3 tests:

![image](https://github.com/Martin-Iliev/Verlet-Integration-Collision-Detection/assets/89903727/f3ef5899-6889-4e34-8bf8-bf8130ba5e23)