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

```cs
public class BackgroundScroller : MonoBehaviour
{
	[SerializeField] private List<BackgroundLayer> _layers;
	public bool running { get; private set; } = false;
	private class DestroyLayerInfo {
		public PausableTimer timer;
		public GameObject container;
		public bool offsetHappened = false;
	}
	
	private readonly Dictionary<BackgroundLayer, DestroyLayerInfo> _destroyInfo = new();
	
	private void Awake() {
		GetComponentInParent<Canvas>();
	}
	private void Update() {
		if (!running) return;
		foreach (DestroyLayerInfo info in _destroyInfo.Values) info.timer?.Update();
	}
	
	public void StartGenerating() {
		for (int i = 1; i < transform.childCount; i++) Destroy(transform.GetChild(i).gameObject);
		
		for (int i = 0; i < _layers.Count; i++) {
			BackgroundLayer layer = _layers[i];
			layer.z = i;
			HandleLayer(layer);
		}
		running = true;
	}
	public void StopGenerating() {
		_destroyInfo.Clear();
		running = false;
	}
	private void HandleLayer(BackgroundLayer pLayer) {
		
		switch (pLayer.scrollMode) {
			case BackgroundLayer.ScrollMode.Repeat:
				GameObject repeatScroller = new GameObject("RepeatScroller");
				repeatScroller.transform.position = pLayer.image.transform.position;
				repeatScroller.transform.SetParent(transform);
				repeatScroller.AddComponent<RepeatScroller>().Initialize(pLayer, this);
				break;
			
			case BackgroundLayer.ScrollMode.Destroy:
				HandleDestroy(pLayer);
				break;
			default:
				throw new ArgumentOutOfRangeException();
		}
		pLayer.image.SetActive(false);
	}
	private void HandleDestroy(BackgroundLayer pLayer) {
		if (!_destroyInfo.ContainsKey(pLayer)) {
			PausableTimer timer = new();
			GameObject newContainer = new(pLayer.name + " container");
			newContainer.transform.SetParent(transform);
					
			DestroyLayerInfo destroyLayerInfo = new() {
				timer = timer,
				container = newContainer,
				offsetHappened = false,
			};
			_destroyInfo.Add(pLayer, destroyLayerInfo);
		}
		
		DestroyLayerInfo info = _destroyInfo[pLayer];
		if (!info.offsetHappened) {
			if (pLayer.offsetSeconds != 0) {
				info.timer.StartTimer(pLayer.offsetSeconds, () => {
					info.offsetHappened = true;
					HandleLayer(pLayer);
				});
			}
			else {
				info.offsetHappened = true;
				HandleLayer(pLayer);
			}
		}
		else {
			GameObject go = Instantiate(pLayer.image, info.container.transform);
			LayerScroller scroller = go.AddComponent<LayerScroller>();
			scroller.Initialize(pLayer, this);
			if (pLayer.randYFactor != 0) {
				RectTransform rectTransform = go.GetComponent<RectTransform>();
				Vector3[] corners = new Vector3[4];
				rectTransform.GetWorldCorners(corners);
				float height = corners[1].y - corners[0].y;
				float midY = corners[1].y - height / 2;
				float newY = Random.Range(midY - height * pLayer.randYFactor, midY + height * pLayer.randYFactor);
				Vector3 position = rectTransform.position;
				position = new Vector3(position.x, newY, position.z);
				rectTransform.position = position;
			}
			info.timer.StartTimer(Random.Range(pLayer.minIntervalSeconds, pLayer.maxIntervalSeconds),
				() => HandleLayer(pLayer));
		}
	}
}
```
![editor1](https://user-images.githubusercontent.com/72610925/236876977-1642f290-8604-4085-a525-8195a74f6eff.png)

