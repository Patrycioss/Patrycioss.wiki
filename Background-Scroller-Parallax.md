I made a parallax background scroller in Unity that allows for adding different layers and give them their own timings. It's also possible to choose between repetition of the piece of background (for mountains for example) or a destroy and spawn way (for clouds for example). The art here below was made by fellow team members for an assignment. https://github.com/WiebeHero/ProjectGameY2T3

![backgroundscroller](https://user-images.githubusercontent.com/72610925/236874655-3ea9461d-c868-448d-b2e5-a0610d1eba74.gif)

I tried to add as much customisability for layers through serialized fields in the editor

Code: https://github.com/WiebeHero/ProjectGameY2T3/blob/3ba58d350f5c0c3e164406097c9ff24f53de3bde/DragonDogs/Assets/Main/_Scripts/FlappyDragon/BackgroundScroller.cs

```cs
public class BackgroundLayer {
	public enum ScrollMode {
		Repeat,
		Destroy,
	}
	
	public GameObject image;
	public ScrollMode scrollMode = ScrollMode.Repeat;
	public string name;
	public float speed = 1;
	
	[Header("When not repeating")]
	public float offsetSeconds = 1;
	public float minIntervalSeconds = 0;
	public float maxIntervalSeconds = 0;
	public float randYFactor = 0;
	public float lifeTime = 5;
	private int _z;
	public int z {
		set => _z = value;
		get => _z;
	}
}
```
![editor1](https://user-images.githubusercontent.com/72610925/236876977-1642f290-8604-4085-a525-8195a74f6eff.png)

