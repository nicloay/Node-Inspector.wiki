In this part we will bind our config to scene objects
Let's start from beginning how our object will interact with each other and how they will run specific animations

# Dialogue Trigger
We will create custom collider (trigger-on) with area. If player come to this area our component will trigger our animation with 2 parameters self object and incoming object.

##DialogueTrigger.cs
```C#
    public class DialogueTrigger : MonoBehaviour {
        public LayerMask OpponentLayerMask;
        public DialogueSequence Dialogue;

        void OnTriggerEnter(Collider other){
            if (((1 << other.gameObject.layer) & OpponentLayerMask.value ) != 0){                                
                Dialogue.StartItem.Execute(gameObject, other.gameObject);
            }
        }
    }
```
We won't lock user input. but in real game you would need to lock user input. or implement OnTriggerExit and terminate dialogue in this case.

Also you can see that we will use layers, so this trigger won't work if someone like enemy monster come to this area.
After that create separated layer of your player and use it as a layer mask for this trigger;

here is how our bender object will looks like, overflow collider and trigger component
![screen shot 2016-03-18 at 11 06 25](https://cloud.githubusercontent.com/assets/1671030/13872189/f1250ec8-ed01-11e5-83c5-324321482837.png)

# Handling Animation 

Let's start with more complex part. Our NPC should open the door, and we want to configure that through our dialogue system. It's not possible to add Animation component to self object. e.g. if our NPC would be able to interact with several external object anywhere we need to store this object links somewhere, or we could access them by tag or separated layers. 

I don't like tags because we could have several doors at the level and if we provide just one tag we won't know which exactly door we need to open. 

I don't like layers because of the same reason as tag and moreover we have limits for total layers number.

This is why I decided create new component which will keep all information about all intractable objects and each objects will have a string key. Unfortunately we will loose ability to use something like combobox in our dialogue config.

## InteractableObjects.cs
```    [System.Serializable]
    public class InteractableObject{
        public string Key;
        public GameObject GameObject;
    }

    public class InteractableObjects : MonoBehaviour {
        public List<InteractableObject> Objects;

        public GameObject GetObjectBykey(string key){
            return Objects.First((arg) => arg.Key.ToLower() == key.ToLower()).GameObject;
        }
    } 
```
So right now we could attach this component to our NPC (Bender) object and give a link with key "door" to it. As you can see we don't handle multiple result here and return just a single object. And if we can't find this object we will return null.

and as our component is ready we need to modify our PlayAnimation config
##PlayAnimation.cs
```C#
 public class PlayAnimation : DialogueNode {
        public Owner         Owner;
        public string        ObjectKey;
        public AnimationClip Animation;
        [OneWay]
        public DialogueNode NextStep;

        public override void Execute(GameObject actor, GameObject opponent)
        {
            GameObject actualOwner = Owner == Owner.Actor ? actor : opponent;
            InteractableObjects objects = actualOwner.GetComponent<InteractableObjects>();
            if (objects == null){
                Debug.LogError("Cant find InteractableObjects on the object", actualOwner);
            } else {
                GameObject actualObject = objects.GetObjectBykey(ObjectKey);
                if (actualObject == null){
                    Debug.LogErrorFormat("Can't find object with key {0} on the object {1}", ObjectKey, actualObject.name );
                } else {
                    Animation animation = actualObject.GetComponent<Animation>();
                    animation.clip = Animation;
                    animation.wrapMode = WrapMode.Once;
                    animation.Play();
                }
            }
        }
    }
```
As you can see I'v added parameter key and owner to this config.

It's time to test this component. what we should do first is make this node as default to do that open node inspector right click on this config and select as default object

![Default node](https://cloud.githubusercontent.com/assets/1671030/13872630/613c7ae0-ed05-11e5-8e0c-879903dae281.png)

After that you would see "Start Node" at the top right corner.

let's create "open door" animation. I won't explain how to do that it's quite standard process. i'll just move this door up and store animation file to Animation folder

And don't forget to setup our play animation config. You need to choose Onwer=Actor,  objectkey=door, Animation=link to your file

We need somehow control our character so let's create one which will go left and right. Add rigid body to your Player game object and lock everything except of _X Position_

##CharacterController.cs
```C#
    public class CharacterController : MonoBehaviour {
        public float Force = 0.5f;
        float xInput = 0.0f;
        
        void Update () {
            xInput = Input.GetAxis("Horizontal");
        }
        
        void FixedUpdate(){        
            GetComponent<Rigidbody>().AddForce(new Vector3(xInput*Force, 0 ,0), ForceMode.VelocityChange);        
        }
    }
```

I've also added kinematic rigid body to our door. 
If you did everything right when you will come to bender he will open the door.

# Message boxes
for this tutorials would be simplest to use Unity ui and show all text at the bottom side of the screen.
We know that we need one text box and max 2 buttons.
So lets create UI Stuff and write single controller which will controll all UI elements.

## UI

Here is my layout

![UI layout](https://cloud.githubusercontent.com/assets/1671030/13874407/280b148c-ed11-11e5-8b98-752f84028a60.png)

And here is a controller which will control all ui elements. and also has a self static variable. it would be our pseudo singleton

##UNDER_CONSTRUCTION
Please see Demo project in the repo. it finished and contains all required changes. Documentation coming soon