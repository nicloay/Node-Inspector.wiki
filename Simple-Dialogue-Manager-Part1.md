# Preface
In this tutorial I'm going to show you how to write simple dialogue system. To do that let's write simple design document
At the end of this part you will get an editor window and first dialogue configurations which would looks like this
![Dialogue editor config](https://cloud.githubusercontent.com/assets/1671030/13869947/652fced4-ecf3-11e5-93d3-1031a97828e8.png)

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


# Programming
## Inventory
Let's define which inventory we would have and how we would work with them.
In this project I'll create a one enum which will contains all game items.

### ItemType.cs
```C#
    public enum ItemType{
        Key,
        Persimmon,
        _SpokeWithBender
    } 
```

I've used a small hack here. All service items i'll start with underscore sign like _SpokeWithBender_ and I'll use this as variable holder. (so we will able to mark players that they finished some dialogue flow). In normal system usually used scriptable languages like Lua, but we don't won't to overcomplicate this project.

### Inventory.cs
And component which we will attach to actors (box, Bender and player). Also let's define some method which we will use later like check whether we have item, increment or decrement item count. because we would want to store item and number so i'll create one more class which would store this info.
```C#
    [Serializable]
    public class Slot{
        public ItemType Item;
        public int  Count;
    }

    public class Inventory : MonoBehaviour {
        public List<Slot> Slots;

        //Could accept negative value
        public void AddItem(ItemType itemType, int count){
            if (count > 0){
                IncreaseItemNumberOn(itemType, count);
            } else {
                DecreaseItemNumberOn(itemType, -count);
            }
        }

        void IncreaseItemNumberOn(ItemType itemType, int count){
            Slot slot = GetSlotForType(itemType);
            if (slot == null){
                slot = new Slot(){
                    Item = itemType,
                    Count = count
                };
            } else {
                slot.Count+= count;
            }
        }

        void DecreaseItemNumberOn(ItemType itemType, int count){
            Slot slot = GetSlotForType(itemType);
            if (slot == null){
               //good we don't have this item, can't remove anything
            } else {
                slot.Count -= count;
                if (slot.Count < 0){
                    Slots.Remove(slot);
                }
            }
        }

        public bool HasItem(ItemType item){
            Slot slot = GetSlotForType(item);
            return slot != null && slot.Count > 0;
        }

        // On later game we can return collection because one item could be stored at several slots
        Slot GetSlotForType(ItemType item){
            return Slots.First((arg) => arg.Item == item);
        }
    }      
```

After that we would need to add this component to our box, player and Bender. and setup items if needed
e.g. this is how box inventory looks like. 

![inventory box](https://cloud.githubusercontent.com/assets/1671030/13838625/dbe0625c-ec2e-11e5-8b21-e257032f6d51.png)

p.s. Don't forget to add empty inventory to the Player

## Sequence configs

Here we need to setup our configs. dialogue flow and so on. We want to config following things

1. Show phrases (this is what NPC will tell us)
2. Player response 1 button (give player options to select several buttons)
3. Player response 2 button (right now we don't support arrays or nesting for nodes this is why we have several configs)
4. Trigger animation (open door)
5. Increment/decrement items (give/take persimmon or key)
6. Check condition (do we have item or not to trigger different dialogue branches)
7. Close Dialogue

And then later we would add triggers to our intractable objects and NPC, and then player will com to this zone npc or object will setup 2 parameters self gameObject and opponent game object and start playing sequences. So inside the config if we would need to check some parameters we will just use standard GetComponent<> behavior to check self or opponent inventory.

So. let's start and make this configurable scriptable objects

### DialogueSequence.cs and DialogueNode.cs

First we need to create some kind of interface who will accept message with actor and opponent info and this class must deprive from ```ScriptableObjectNode``` because this class contains editor ui rect info. position of our node inside graph. As you can se it marked as ```[OneWay]``` because we want to link all our object to properties.

```C# 
    [OneWay]
    public abstract class DialogueNode : ScriptableObjectNode {
        public abstract void Execute(GameObject actor, GameObject opponent);
    }  
``` 

And this is our dialogue holder it will keep all config nodes. 

```C#
    [CreateAssetMenu(menuName = "NodeInspectorDemo/Dialogue")]
    public class DialogueSequence : ScriptableObject {
        [GraphAttribute("StartItem")]
        public List<DialogueNode> Items;
        public DialogueNode StartItem;

    }
```
```GraphAttribute``` parameter is a a name of the property which used to identify first node what we should use on dialogue start.

### ShowPhrase.cs
At the phrase we would nee to use some kind of controller which will show the text on the screen, but we didn't implement it yet, so it's just commented here. Also we would define who will say this phrase
```C#
public enum PhraseOwner{
        Actor,
        Opponent
    }

    public class ShowPhrase : DialogueNode {
        public PhraseOwner Owner;
        public string Text;
        [OneWay]
        public DialogueNode NextStep;

        public override void Execute(GameObject actor, GameObject opponent)
        {
            throw new System.NotImplementedException();
        }
    }
```
As you can see we use attribute ```[OneWay]``` it identify which node we would call next. I think we will wait while user press button to go to the next node

###PlayerResponse.cs

```C#
    public class PlayerResponse : DialogueNode {
        public string Caption;
        [OneWay]
        public DialogueNode NextStep;

        public override void Execute(GameObject actor, GameObject opponent)
        {
            throw new System.NotImplementedException();
        }            
    }

    public class PlayerResponse2Button : DialogueNode {
        public string Caption1;
        [OneWay]
        public DialogueNode NextStepOn1;

        public string Caption2;
        [OneWay]
        public DialogueNode NextStepOn2;

        public override void Execute(GameObject actor, GameObject opponent)
        {
            throw new System.NotImplementedException();
        }            
    }
```

###PlayAnimation.cs
Here we would have a link to another external asset. it's not an issue at all.
```C#
    public class PlayAnimation : DialogueNode {
        public AnimationClip Animation;
        [OneWay]
        public DialogueNode NextStep;

        public override void Execute(GameObject actor, GameObject opponent)
        {
            throw new System.NotImplementedException();
        }
    }
```

###AddItem.cs
Here we can use inventory method which we created before
```C#
 public class AddItem : DialogueNode {
        public Owner    Owner;
        public ItemType ItemType;
        public int      ItemNumber;
        [OneWay]
        public DialogueNode NextStep;

        public override void Execute(GameObject actor, GameObject opponent)
        {
            GameObject actualOwner = Owner == Owner.Actor ? actor : opponent;
            Inventory inventory = actualOwner.GetComponent<Inventory>();
            if (inventory == null){
                Debug.LogErrorFormat("can't find inventory on {0} gameObject ", actualOwner.name, actualOwner);
            } else {
                inventory.AddItem(ItemType, ItemNumber);
            }
            NextStep.Execute(actor, opponent);
        }
    }
```

###HasItem.cs
On the full game probably would be reasonable to create more complex condition like how many items we have whether it has specific count and so on but for now we will just check is it exists or not.
we would use copy paste code  from previous class, but if you will use it one more time in another node, don't forget to extract method and use it.
```C#
    public class HasItem : DialogueNode {
        public Owner Owner;
        public ItemType Item;

        [OneWay]
        public DialogueNode Yes;
        [OneWay]
        public DialogueNode No;


        public override void Execute(GameObject actor, GameObject opponent)
        {
            GameObject actualOwner = Owner == Owner.Actor ? actor : opponent;
            Inventory inventory = actualOwner.GetComponent<Inventory>();
            if (inventory == null){
                Debug.LogErrorFormat("can't find inventory on {0} gameObject ", actualOwner.name, actualOwner);
            } else {
                if (inventory.HasItem(Item)){
                    Yes.Execute(actor, opponent);
                } else {
                    No.Execute(actor, opponent);
                }
            }
        }
    }
```
### CloseDialogue.cs
I wan't to make sure that we closed all popup windows here. not sure maybe we can just delete it
```C#
    public class CloseDialogue : DialogueNode {
        
        public override void Execute(GameObject actor, GameObject opponent)
        {
            throw new System.NotImplementedException();
        }
    }
```

p.s. One more thing what you can create is a node which has Dialogue(our main graph) as parameter, so in this case you can split one complex dialogue to sub dialogue branches.

## Design first dialogue
Ok. Now we have all configs node. so let's create our first dialogue config. Create separated folder for configs and go to context menu (right mouse button) and click _Create/NodeInspectorDemo/Dialogue_ or another one which you provide above for your dialogue

Then you need to open NodeInspector it locate at the top unity bar _Window/NodeInspector_
This inspector works for all selected in project tab configs. so if you don't select your dialogue it will show nothing
On TopLeft corner  on the inspector bar you will find option _Create_. Use it to create new node configs.

![NodeInspector create menu](https://cloud.githubusercontent.com/assets/1671030/13841507/bcdfc92e-ec42-11e5-95ea-fe0f41fea2da.png)

 so let's create some instances and create our first dialogue.

This is what i've got for our Bender NPC.