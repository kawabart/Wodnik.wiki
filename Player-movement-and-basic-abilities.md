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
## Push to ground
While close to the enemy, player can use *LMB* to push enemy to the ground (make them "Downed"). This doesnt hurt enemy in any way - just makes them lie on the ground for some time.

Push is applied in the direction player coursor or pad aims. While pushing, player rotation changes to face that direction. 

Push can apply small force to an object.

<img width="227" src="https://github.com/user-attachments/assets/82370f39-2f7b-4155-9d6c-d01b003aae9c" />

## Aim (and throw)
We can aim with **right mouse button/left trigger (Hold)**. Aiming snaps to interactive elements like bodies on the ground, enemies, weapons on the ground etc. Whe hold the body/weapon as long as Aim button is held. We can drop item/body by letting go of aim, or for example **throw object** (**LMB**).

## Grab
From the distance, we can quickly catch someones leg and throw them to the ground. 

<img width="600" src="https://github.com/user-attachments/assets/98cd0869-31c3-4a5d-8d46-1c7b960494cb" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/f25ce228-ad4d-44de-8d34-6f50df44aa0b" />

If we won't let go of the button, it smoothly transitions into "Drag" ability.

We can also aim at and drag small elements of the environment, like weapons dropped by enemies.

## Drag
We can drag ragdoll-like downed enemy - to hide them in bushes or drag to water. Similarly we can drag other medium to small dynamic objects, like crates, stones, tools and weapons.

<img width="350"  alt="image" src="https://github.com/user-attachments/assets/1fe88aef-5da9-426b-a52c-720835beea14" />

## Push
Doesnt do damage itself, but can push entities away - for example an enemy towards the barrel, or barrel towards the enemy. Basically works like kicking in games like Dark Messiah, Duke Nukem 3D, Noita - adds velocity impulse to an object in front of the player.

<img width="600" src="https://github.com/user-attachments/assets/6d4e400e-95e6-4a36-be03-8b71b7325f44" />

Can be really powerfull while coupled with environmental interactions - like pushing an enemy to water, on spikes, other enemy, unstable, marshy ground etc.

<img width="600" src="https://github.com/user-attachments/assets/93407b5d-6a82-42cc-8f67-3d8b6789d549" />
<img width="600" src="https://github.com/user-attachments/assets/02bdd94c-7d89-47d1-b020-96a1af7b13fa" />

Controls: **left mouse button/west button** for default push 

## Finisher
We can finish off downed enemy. This lasts about a second, during which we're vulnerable to attacks.

<img width="384"  alt="image" src="https://github.com/user-attachments/assets/0a508dd4-d754-469f-b10e-44674fecf992" />

# [Additional abilities](https://github.com/kawabart/Wodnik/wiki/Additional-player-abilities)






