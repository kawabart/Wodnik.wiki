# Movement
Player's basic movement is quiet and quick crawl on the ground.

![walkcycle gif](https://github.com/user-attachments/assets/3add9b73-b77a-419b-b770-de2fd91643e3)

## Controls
We can use **WSAD/left stick** to control player in any direction. Additionaly, we can use **mouse/right stick** to control direction the player is facing - similar to GTA I and II, or Hotline Miami.

Player is able to move in any direction (altought on a keyboard its limited to 8 directions by hardware inputs) on a 2D plane. Theres no jumping, climbing, or any other mechanic that would change player's Y value - altough visually he might look like he's lower when for example he's swimming under water. Collisions with environment should block player from walking trough level boundries and other elements of blockout - but there shouldnt be any friction, player should move smoothly along the lines of collision.

This is a nightmarish superhuman crawl - player can move pretty fast this way, similar to a lizard or spider.

Different terrain types affect player movement speed. While in water, character moves even faster.

## Visuals
Player animations will use procedural animation/IK for a creepy spider-like crawl - for now the images can be used. Animation speed should be connected to player speed.

<img width="32" height="63" alt="player_walk0" src="https://github.com/user-attachments/assets/9de2c744-db09-41f4-ab8c-315f840fc57f" />
<img width="32" height="63" alt="player_walk1" src="https://github.com/user-attachments/assets/56bf47c4-1bf7-4983-ad69-5b36fb87b41e" />

# Player abilities
## Push
Doesnt do damage itself, but can push entities away - for example an enemy towards the barrel, or barrel towards the enemy. Basically works like kicking in games like Dark Messiah, Duke Nukem 3D, Noita - adds velocity impulse to an object in front of the player.

<img width="365" height="259" alt="image" src="https://github.com/user-attachments/assets/6d4e400e-95e6-4a36-be03-8b71b7325f44" />

Can be really powerfull while coupled with environmental interactions - like pushing an enemy to water, on spikes, other enemy, unstable, marshy ground etc.
<img width="848" height="848" alt="image" src="https://github.com/user-attachments/assets/93407b5d-6a82-42cc-8f67-3d8b6789d549" />
<img width="775" height="398" alt="image" src="https://github.com/user-attachments/assets/02bdd94c-7d89-47d1-b020-96a1af7b13fa" />


## Grab

Applied with **right mouse button/left trigger**. Lasts as long as the button is held.
Player can grab the entity (prop or a [vulnerable](https://github.com/kawabart/Wodnik/wiki/Enemy#vulnerability) enemy). Grabbed object is floating in front of player as if controlled by telekinesis. Grabbed entity can be thrown ("pushed" in direction), destroyed, carried in front of the player, used as the shield, or let go (object then falls to the ground in place).

<img width="341" height="415" alt="image" src="https://github.com/user-attachments/assets/c9dbb615-7e90-4125-ada2-3d60e8951df0" /><img width="335" height="399" alt="image" src="https://github.com/user-attachments/assets/f01e6cce-1c9e-48e3-8a9e-e9cd7a5825e1" />

Grab can be performed from water. Grabbed object is then destroyed/killed.

Mechanicaly - theres a point in front of the player, that grabbed objects lerps to. Grabbed object should follow this points position and orientation, but with a slight delay and swaying motion.

## Devour/takedown
One shot devouring kill. Can be performed on [vulnerable](https://github.com/kawabart/Wodnik/wiki/Enemy#vulnerability) enemies.

<img width="417" height="421" alt="image" src="https://github.com/user-attachments/assets/d7c3fdda-c154-4eb6-8657-f6866b072806" />


_It's basically a contextual action, with loads of different contexts - perhaps it would be easier (less edge cases, animations, inputs etc) to allow devour only on grabbed enemies. But that's also not ideal, cos what if we want to grab enemy that's attacking us, but accidentally grab a crate or dying body next to it..._

# [Additional abilities](https://github.com/kawabart/Wodnik/wiki/Additional-player-abilities)





