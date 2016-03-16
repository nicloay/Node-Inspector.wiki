# Preface
In this tutorial I'm going to show you how to write simple dialogue system. To do that let's write simple design document
# Idea
1. Player spawned at closed room with box NPC and one door. Each elements is a built in unity 3d objects (cubes, spheres, capsules.)
2. At the left side we have a box. If user come to this box he will get a message "this box is closed. do you have a key?"
3. on the ride side we have a door, and one more character let's say... Bender.
4. Character has following commands and dialogue sequences 
4. 1. (D) - dialogue phrase 
4. 2. (c) - command 
4. 3. (P) [ok] [no] - player response with one-two buttons "ok" "no" in this case could be long one like [see you later, bye]
 
![level design](https://cloud.githubusercontent.com/assets/1671030/13818222/1b28c488-eba6-11e5-8dd8-86c2f4f1a714.png)

# Bender Sequences:

1. 
 * (D) you shall not pass
 * (P) [but i want to pee]
 * (D) I wan't to tell you something...  "Luke i'm your father"
 * (P) [Hey just let me in]
 * (D) Ok Jerzy, but you must bring me a persimmon
 * (P) [Where i can find a persimmon?]
 * (D) In that green box. here is a key
 * (C) give key to player (store key at player inventory)
 * (P) good (C) exit from dialogue
 * (P) [could you repeat please] (c) repeat sequence from beginning 
2.
 * (D) Did you find the persimmon?
 * (P) [Not yet]
   * (D) And what are you doing here?
    * (P) "I'll be right back"
    * (C) exit from dialogue
 * (C) [yes, here you are(give key to bender)]
   * (D) Let's see.. iftaḥ yā simsim... тыщ пыщ
    * (c) get persimmon from player inventory
    * (c) open door (physical)
    * (c) exit from dialogue


# Box sequences

1.
In case if player don't have a key
 * (D) You don't have a key
 * (P) Ok
 * (c) exit from dialogue

2.
In case have a key
 * (P) [open box]
 * (D) you've got a persimmon
 * (c) put persimmon to player inventory
 * (P) exit
 * (c) exit from dialogue




