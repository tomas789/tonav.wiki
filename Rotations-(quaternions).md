# Rotations

There are few possibilities how to express rotations in 3D. I use mostly quaternions because they have few advantages such having no singularities (gimbal lock, [YouTube](https://www.youtube.com/watch?v=zc8b2Jo7mno&t=416s), [Wiki](https://en.wikipedia.org/wiki/Gimbal_lock)) an being minimal representation (only 4 numbers, 3 are not enough in 3D).

When working with rotations in 3D one have to be sure which rotation is which. It is important especially for quaternions because there are two major notations - Hammilton and JPL (yes, it is named after NASA Jet Propulsion Laboratory). Most of the world and libraries uses Hammilton notations. Especially Eigen uses it. On the other hand JPL is used by JPL (obviously) and some other folks. They work about the same but with some very important distinctions such as Hamilton is right handed and JPL is left handed. Luckily conversion between them is just a matter of conjugating them but you have to be very careful!

## Active vs. passive

Passive means that vector stays and its me who rotates. Active means I stand still and vector rotates. For example
* I have a vector expressed in body frame and I want express the same vector in global coordinates -> _use passive rotation_.
* I have a vector in expressed global frame and the vector rotates -> _use active rotation_. 