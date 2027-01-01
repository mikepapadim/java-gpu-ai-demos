# AI on the GPU, all of it in Java

Twenty-three demos that you can touch. The web server, the neural networks and the code on the GPU are all Java, in one process.

[![A tour of nine of the demos and of the frameworks below them](media/java-ai-stack.gif)](https://mikepapadim.github.io/java-gpu-ai-demos/)

**[Watch the video](https://mikepapadim.github.io/java-gpu-ai-demos/)** (68 seconds, no sound; made before the fourteen newest demos; [Inferno4j](media/inferno4j.mp4) and [Cut Me a Trailer](media/cut-me-a-trailer.mp4) have their own, with sound, and [Any City](media/any-city.mp4), [Tower Catch](media/tower-catch.mp4), [Time Will Tell](media/time-will-tell.mp4) and [Crossed Curves](media/crossed-curves.mp4) without), or [download it](media/java-ai-stack.mp4). The recordings are real sessions, most of them sped up.

## The demos

Click one for its source and how it works.

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/jhive"><img src="media/jhive.gif" alt="jHive" width="100%"></a><br><b><a href="https://github.com/mikepapadim/jhive">jHive</a></b><br>A million particles. Draw a shape and they become it, or type a wish and a language model in the same process moves them.<br><code>jbang jhive@mikepapadim/jhive</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/hologram"><img src="media/hologram.gif" alt="Hologram" width="100%"></a><br><b><a href="https://github.com/mikepapadim/hologram">Hologram</a></b><br>Your webcam in 3D. A neural network looks at an ordinary picture and sees how far away everything is.<br><code>jbang hologram@mikepapadim/hologram</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/learn-to-walk"><img src="media/learn-to-walk.gif" alt="Learn to Walk" width="100%"></a><br><b><a href="https://github.com/mikepapadim/learn-to-walk">Learn to Walk</a></b><br>Paint a body out of muscles and watch it learn to walk. 2,048 creatures try at once; nobody shows them how.<br><code>jbang walk@mikepapadim/learn-to-walk</code></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/dream-arcade"><img src="media/dream-arcade.gif" alt="Dream Arcade" width="100%"></a><br><b><a href="https://github.com/mikepapadim/dream-arcade">Dream Arcade</a></b><br>A brick game with no game code. A neural network imagines every frame while you play.<br><code>jbang dream@mikepapadim/dream-arcade</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/living-pictures"><img src="media/living-pictures.gif" alt="Living Pictures" width="100%"></a><br><b><a href="https://github.com/mikepapadim/living-pictures">Living Pictures</a></b><br>Every dot is a cell that sees only its neighbours. Together they grow a creature, and heal it when you cut it.<br><code>jbang living@mikepapadim/living-pictures</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/watch-it-learn"><img src="media/watch-it-learn.gif" alt="Watch It Learn" width="100%"></a><br><b><a href="https://github.com/mikepapadim/watch-it-learn">Watch It Learn</a></b><br>Two neural networks learn your picture by heart while you watch, and you see what single neurons see.<br><code>jbang learn@mikepapadim/watch-it-learn</code></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/boundary-battle"><img src="media/boundary-battle.gif" alt="Boundary Battle" width="100%"></a><br><b><a href="https://github.com/mikepapadim/boundary-battle">Boundary Battle</a></b><br>Paint coloured dots. Six ways to learn, from a decision tree to a neural network, colour in the rest.<br><code>jbang battle@mikepapadim/boundary-battle</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/finish-my-doodle"><img src="media/finish-my-doodle.gif" alt="Finish My Doodle" width="100%"></a><br><b><a href="https://github.com/mikepapadim/finish-my-doodle">Finish My Doodle</a></b><br>Draw a circle and say "cat". A neural network finishes your drawing in twelve ways.<br><code>jbang finish@mikepapadim/finish-my-doodle</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/doodle-search"><img src="media/doodle-search.gif" alt="Doodle Search" width="100%"></a><br><b><a href="https://github.com/mikepapadim/doodle-search">Doodle Search</a></b><br>While you draw, the GPU looks through a million doodles for the closest ones, in about a millisecond.<br><code>jbang doodles@mikepapadim/doodle-search</code></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/inferno4j"><img src="media/inferno4j.gif" alt="Inferno4j" width="100%"></a><br><b><a href="https://github.com/mikepapadim/inferno4j">Inferno4j</a></b><br>A shooter where every picture is ray traced. Lamps throw shadows, fireballs light up the corridor, and a neural network cleans the light.<br><code>jbang inferno@mikepapadim/inferno4j</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/spot-the-flaw"><img src="media/spot-the-flaw.gif" alt="Spot the Flaw" width="100%"></a><br><b><a href="https://github.com/mikepapadim/spot-the-flaw">Spot the Flaw</a></b><br>Show it eight good parts. It has never seen a bad one, and finds them anyway: what is missing, broken or bitten, and where.<br><code>jbang flaw@mikepapadim/spot-the-flaw</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/shape-the-wind"><img src="media/shape-the-wind.gif" alt="Shape the Wind" width="100%"></a><br><b><a href="https://github.com/mikepapadim/shape-the-wind">Shape the Wind</a></b><br>Draw anything and see the wind around it. Press a button, and your drawing bends itself into something with less drag, measured.<br><code>jbang wind@mikepapadim/shape-the-wind</code></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/ask-the-city"><img src="media/ask-the-city.gif" alt="Ask the City" width="100%"></a><br><b><a href="https://github.com/mikepapadim/ask-the-city">Ask the City</a></b><br>Ask a year of New York taxi trips a question, in your own words. A language model and a search through 43 million trips, on your own GPU.<br><code>jbang city@mikepapadim/ask-the-city</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/rain-ahead"><img src="media/rain-ahead.gif" alt="Rain Ahead" width="100%"></a><br><b><a href="https://github.com/mikepapadim/rain-ahead">Rain Ahead</a></b><br>Pick a storm, or the radar of right now. A neural network imagines eight possible next hours out of noise.<br><code>jbang rain@mikepapadim/rain-ahead</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/talk-of-the-sky"><img src="media/talk-of-the-sky.gif" alt="Talk of the Sky" width="100%"></a><br><b><a href="https://github.com/mikepapadim/talk-of-the-sky">Talk of the Sky</a></b><br>What the world writes on Bluesky right now, as a night sky. A neural network reads each post, and it lands next to those that mean the same, in any language.<br><code>jbang sky@mikepapadim/talk-of-the-sky</code></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/next-strike"><img src="media/next-strike.gif" alt="Next Strike" width="100%"></a><br><b><a href="https://github.com/mikepapadim/next-strike">Next Strike</a></b><br>Where will lightning strike in the next hour? A neural network marks it on a 3D globe, for a thunderstorm over Athens that a satellite recorded.<br><code>jbang strike@mikepapadim/next-strike</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/cut-me-a-trailer"><img src="media/cut-me-a-trailer.gif" alt="Cut Me a Trailer" width="100%"></a><br><b><a href="https://github.com/mikepapadim/cut-me-a-trailer">Cut Me a Trailer</a></b><br>Name any kind of film, and two seconds later a real one has a trailer for it. One network looks, a language model directs, the titles stand behind the actors, and a voice on the CPU reads them.<br><code>jbang trailer@mikepapadim/cut-me-a-trailer</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/darkroom"><img src="media/darkroom.gif" alt="Darkroom" width="100%"></a><br><b><a href="https://github.com/mikepapadim/darkroom">Darkroom</a></b><br>Describe a photograph, and watch it develop: rough and red first, then sharp, at 1024 x 1024. Or make four drafts and print the best one large. Then change it by a sentence: "make it winter". The image model FLUX.2 klein 4B, run by Java. A language model on the CPU helps with the words.<br><code>jbang darkroom@mikepapadim</code></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/any-city"><img src="media/any-city.gif" alt="Any City" width="100%"></a><br><b><a href="https://github.com/mikepapadim/any-city">Any City</a></b><br>Type "Paris, an hour before sunset", and it rises. Java reads the buildings of any city out of a public map of 278 GB, neural networks guess the heights that nobody has mapped, and the GPU traces the sun through the streets.<br><code>jbang anycity@mikepapadim/any-city</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tower-catch"><img src="media/tower-catch.gif" alt="Tower Catch" width="100%"></a><br><b><a href="https://github.com/mikepapadim/tower-catch">Tower Catch</a></b><br>Launch a Starship, and catch both of its stages with the arms of the tower. Two neural networks fly them, the GPU flies thousands of possible futures ahead, and it draws the fire and the real sky. Then switch off some engines.<br><code>jbang catch@mikepapadim/tower-catch</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tiny-digits"><img src="media/tiny-digits.gif" alt="Tiny Digits" width="100%"></a><br><b><a href="https://github.com/mikepapadim/tiny-digits">Tiny Digits</a></b><br>One short Java method reads your handwriting. The text in the middle of it is everything it has learned. Press a button, and thousands of random texts learn to read on the GPU while you watch.<br><code>jbang tiny@mikepapadim/tiny-digits</code></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/time-will-tell"><img src="media/time-will-tell.gif" alt="Time Will Tell" width="100%"></a><br><b><a href="https://github.com/mikepapadim/time-will-tell">Time Will Tell</a></b><br>Nine neural networks learn from 8,873 patients who lives how long, although nobody knows it for a third of them. Watch them sort the dots, then change the age of a patient, and the curve of their chances bends.<br><code>jbang tell@mikepapadim</code></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/crossed-curves"><img src="media/crossed-curves.gif" alt="Crossed Curves" width="100%"></a><br><b><a href="https://github.com/mikepapadim/crossed-curves">Crossed Curves</a></b><br>The smoothed hazards of a clinical trial cross. Real, or chance? Java simulates thousands of trials like it in a fraction of a second, and the answer moves with the sliders. Checked against R, and it also runs without a GPU.<br><code>jbang crossed@mikepapadim</code></td>
</tr>
</table>

## Run one

With [JBang](https://www.jbang.dev/download/), without cloning anything. For example:

```bash
jbang hologram@mikepapadim/hologram
```

Then open the address that it prints. You need Linux x86-64, an NVIDIA GPU with its driver, and the CUDA toolkit. *Crossed Curves* also runs without the GPU. The README of each demo says which
versions, and what it downloads. JBang fetches the JDK. TornadoVM comes from Maven Central, so there is no SDK to install.

Apple silicon: the Metal driver is included in most of them, and [Inferno4j](https://github.com/mikepapadim/inferno4j) is tested on an M4 Pro. *Darkroom* has no Mac version yet, and the other newer demos have not been tested on a Mac. Reports are welcome.

## The stack

| | | |
|---|---|---|
| <img src="logos/quarkus.svg" height="36" alt=""> <img src="logos/micronaut.png" height="36" alt=""> | [Quarkus](https://quarkus.io), [Micronaut](https://micronaut.io) | The web app: pages and live WebSockets |
| Parquet | [Hardwood](https://github.com/hardwood-hq/hardwood) | The data: reads only the needed parts of Parquet files, also over the web |
| <img src="logos/langchain4j.png" height="36" alt=""> <img src="logos/jinfer.png" height="36" alt=""> | [LangChain4j](https://docs.langchain4j.dev), jinfer, [jitLLM](https://github.com/beehive-lab/jitllm) | The language models, inside the same process |
| <img src="logos/jitnn.svg" height="36" alt=""> | [jitNN](https://github.com/beestream-ai/jitNN) | The neural networks and classical machine learning: building, training, running |
| <img src="logos/tornadovm.png" height="36" alt=""> | [TornadoVM](https://github.com/beehive-lab/TornadoVM) | The GPU: compiles Java methods to GPU kernels while the program runs |
| Java | [OpenJDK 25](https://openjdk.org), [Project Leyden](https://openjdk.org/projects/leyden/) | The JVM. With an AOT cache, the page of seven of these demos is up in 0.15 to 0.21 s |
| <img src="logos/jbang.png" height="36" alt=""> | [JBang](https://www.jbang.dev) | The start: one command, nothing to clone |

Which demo uses what:

| Demo | Frameworks |
|---|---|
| [jHive](https://github.com/mikepapadim/jhive) | OpenJDK, Quarkus, LangChain4j, jinfer, jitNN, TornadoVM |
| [Hologram](https://github.com/mikepapadim/hologram) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Learn to Walk](https://github.com/mikepapadim/learn-to-walk) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Dream Arcade](https://github.com/mikepapadim/dream-arcade) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Living Pictures](https://github.com/mikepapadim/living-pictures) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Watch It Learn](https://github.com/mikepapadim/watch-it-learn) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Boundary Battle](https://github.com/mikepapadim/boundary-battle) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Finish My Doodle](https://github.com/mikepapadim/finish-my-doodle) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Doodle Search](https://github.com/mikepapadim/doodle-search) | OpenJDK, Micronaut, jitNN, TornadoVM |
| [Inferno4j](https://github.com/mikepapadim/inferno4j) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Spot the Flaw](https://github.com/mikepapadim/spot-the-flaw) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Shape the Wind](https://github.com/mikepapadim/shape-the-wind) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Ask the City](https://github.com/mikepapadim/ask-the-city) | OpenJDK, Quarkus, LangChain4j, jitLLM, TornadoVM |
| [Rain Ahead](https://github.com/mikepapadim/rain-ahead) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Talk of the Sky](https://github.com/mikepapadim/talk-of-the-sky) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Next Strike](https://github.com/mikepapadim/next-strike) | OpenJDK, Quarkus, TornadoVM, jitNN |
| [Cut Me a Trailer](https://github.com/mikepapadim/cut-me-a-trailer) | OpenJDK, Quarkus, LangChain4j, jitLLM, jitNN, TornadoVM, [jinfer](https://github.com/qxoticai/qxotic) |
| [Darkroom](https://github.com/mikepapadim/darkroom) | OpenJDK, Quarkus, LangChain4j, jitNN, TornadoVM, [jinfer](https://github.com/qxoticai/qxotic) |
| [Any City](https://github.com/mikepapadim/any-city) | OpenJDK, Quarkus, [Hardwood](https://github.com/hardwood-hq/hardwood), LangChain4j, jitNN, TornadoVM, [jinfer](https://github.com/qxoticai/qxotic) |
| [Tower Catch](https://github.com/mikepapadim/tower-catch) | OpenJDK, Quarkus, LangChain4j, jitNN, TornadoVM, [jinfer](https://github.com/qxoticai/qxotic) |
| [Tiny Digits](https://github.com/mikepapadim/tiny-digits) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Time Will Tell](https://github.com/mikepapadim/time-will-tell) | OpenJDK, Quarkus, jitNN, TornadoVM |
| [Crossed Curves](https://github.com/mikepapadim/crossed-curves) | OpenJDK, Quarkus, jitNN, TornadoVM |

In *Hologram*, the network was trained by others in Python ([Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2)); Java runs it. The same is true of [DINOv2](https://github.com/facebookresearch/dinov2) in *Spot the Flaw*, [Qwen3](https://github.com/QwenLM/Qwen3) in *Ask the City*, *Cut Me a Trailer* and *Darkroom*, Qwen3.5 in *Any City* and *Tower Catch*, [FLUX.2 klein](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) in *Darkroom*, [CLIP](https://github.com/openai/CLIP), Depth Anything V2 and [Inflect](https://github.com/owenawsong/Inflect) in *Cut Me a Trailer*, and [MiniLM](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) in *Talk of the Sky*. The networks of *Shape the Wind* and *Rain Ahead*, those for heights in *Any City* and the pilots in *Tower Catch* were trained in Java.

The levels, pictures and sounds in *Inferno4j* are from [Freedoom](https://freedoom.github.io); its licence is in [NOTICE](NOTICE).

## More

- [Curated demos](https://github.com/beehive-lab/TornadoVM/discussions/1489): all public TornadoVM demos, also for LLMs, CUDA libraries and existing Java libraries.
- Make your own: [TornadoVM](https://github.com/beehive-lab/TornadoVM) and [jitNN](https://github.com/beestream-ai/jitNN).

## License and credits

The text and the recordings are under the [Apache License 2.0](LICENSE), except for what belongs to others:

- The llama in the recordings of *Hologram* is from [Caminandes 3: Llamigos](https://studio.blender.org/films/caminandes-3/), © Blender Foundation, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); it is shown changed.
- The film in the recordings of *Cut Me a Trailer* is [Sprite Fright](https://studio.blender.org/films/sprite-fright/), © Blender Foundation, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); it is shown changed.
- The parts in the recordings of *Spot the Flaw* are from [VisA](https://github.com/amazon-science/spot-diff), © Amazon, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); they are shown changed.
- The radar pictures in *Rain Ahead* are made from public data of NOAA, and the map in *Ask the City* from public data of New York City. Neither endorses the demos.
- The clouds and the lightning in *Next Strike* contain modified EUMETSAT Meteosat data 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). EUMETSAT does not endorse the demo.
- *Talk of the Sky* shows public posts without names, and has no connection to Bluesky.
- The buildings in *Any City* are © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and [Overture Maps Foundation](https://docs.overturemaps.org/attribution/), under the [ODbL](https://opendatacommons.org/licenses/odbl/1-0/).
- The stars in *Tower Catch* are from the [HYG database](https://codeberg.org/astronexus/hyg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), and the Milky Way is from [NASA's Deep Star Maps 2020](https://svs.gsfc.nasa.gov/4851). The demo has no connection to SpaceX or NASA.
- *Tiny Digits* is after [an idea by Miles Cranmer](https://x.com/MilesCranmer/status/2137236204248764563), who did it in 154 bytes of Python.
- *Time Will Tell* follows [pycox](https://github.com/havakv/pycox) by Håvard Kvamme, and shows patients of the SUPPORT study (1995) from the repository of [DeepSurv](https://github.com/jaredleekatzman/DeepSurv). It is not medical advice.
- *Crossed Curves* follows a [published study](https://github.com/AstraZeneca/smoothed-hazard-simulation-external) by AstraZeneca. It is an independent project, not affiliated with or endorsed by AstraZeneca, and not a validated system for medical decisions.
- The pictures in *Darkroom* are AI-generated. The demo has no connection to Black Forest Labs.
- *Under the Wave off Kanagawa* by Hokusai and *The Starry Night* by Van Gogh are in the public domain.
- The logos belong to their projects and only show what the demos are built with. These projects do not endorse the demos.
