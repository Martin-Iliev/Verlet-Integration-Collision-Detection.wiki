# Picking what algorithm to use.

## Euler Vs Verlet

My first idea was to just google what the algorithms are, then implement them and see which one is better, but I immediately had a problem:

![image](https://github.com/Martin-Iliev/Verlet-Integration-Collision-Detection/assets/89903727/34a5f478-dbe3-43f2-8f85-f37d07820e52)
![image](https://github.com/Martin-Iliev/Verlet-Integration-Collision-Detection/assets/89903727/91914289-d467-436a-86ca-54bb0ae2852f)


I have no idea what any of this means^

So I immediately did what any second rate programmer like me would do and googled the explanations instead which lead to this:

### Euler 
Adds the velocity vector to the position of the object

![image](https://github.com/Martin-Iliev/Verlet-Integration-Collision-Detection/assets/89903727/e749c827-a3a4-44b9-8cbe-a482a5c9e45b)

![image](https://github.com/Martin-Iliev/Verlet-Integration-Collision-Detection/assets/89903727/9f5b278b-a6ec-4789-99b7-fdf9e0ea9c6c)

![image](https://github.com/Martin-Iliev/Verlet-Integration-Collision-Detection/assets/89903727/bd1bf6f6-7551-4b86-aa82-8c1eb99bf996)

One of the problems with Euler integration is that it gains energy over time due to an approximation error. Every time we calculate the position it overshoots by a little bit.

### Verlet
Uses the current and old position of the particle to calculate the velocity

![Screenshot_6](https://github.com/Martin-Iliev/Verlet-Integration-Collision-Detection/assets/89903727/b5e80f71-2226-4657-8b31-c127838915c6)

While Verlet uses more computational power it is also way more accurate which is needed in our simulation since I plan on adding many objects!
