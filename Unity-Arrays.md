Arrays are great ways to store data
```csharp
public Sound[] sounds;

public void Play(string name)
        {
            Sound s = Array.Find(sounds, sound => sound.name == name); //Finds Sound object by name
            if (s == null)
            {
                Debug.LogWarning("Sound: " + name + " not found!");
                return;
            }
            s.source.volume = s.volume;
            s.source.Play()
        }
```
Custom Class Sound used to store data in Array
```csharp 
[System.Serializable]
    public class Sound
    {
        public string name;
        public AudioMixerGroup mixerGroup;
        public AudioClip clip;
        [Range(0f, 1f)]
        public float volume;
        [Range(.1f, 3f)]
        public float pitch = 1f;
        public bool loop;
        public bool theme = false;
        public float transitionTime = 1f;

        [HideInInspector]
        public AudioSource source;

    }
```
## Mod to Loop Collections
Neat little solution to allow for interation over whole array without error once it gets past errors length. This is not the best example
of how to use it but it does show the syntax which is the important part.
```csharp
private AudioSource _source;

private AudioClip[] _clips;

private int _clipIndex;

_source.clip = _clips[_clipIndex++ % _clips.Length] // loops back to 0 once it reaches the end
```

# Lists
## Finding index of item in list;
```
List < string > myList = new List < string > () {
         "Football",
         "Soccer",
         "Tennis",
      };

      // finding index
      int index = myList.FindIndex(a => a.Contains("Tennis"));

//Find index of custom class in list
selectRoomSizeDRP.value = roomSizes.FindIndex(a => a == roomData.roomSizeVariable);
```

