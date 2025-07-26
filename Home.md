<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Story Collection</title>
  <link rel="stylesheet" href="style.css">
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #FFE7E9;
      margin: 0;
      padding: 0;
    }
    .container {
      padding: 20px;
      max-width: 800px;
      margin: auto;
      text-align: center;
    }
    .buttons button {
      margin: 10px;
      padding: 10px 20px;
      font-size: 16px;
      cursor: pointer;
    }
    .story {
      display: none;
      margin-top: 30px;
      padding: 20px;
      background: #f4f4f4;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>🌙 My Illustrated Stories</h1>
    <p>Click a button below to read a short illustrated story.</p>

    <div class="buttons">
      <button onclick="showStory('story1')">Story 1</button>
      <button onclick="showStory('story2')">Story 2</button>
      <button onclick="showStory('story3')">Story 3</button>
      <button onclick="showStory('story4')">Story 4</button>
      <button onclick="showStory('story5')">Story 5</button>
      <button onclick="showStory('story6')">Story 6</button>
      <button onclick="showStory('story7')">Story 7</button>
      <button onclick="showStory('story8')">Story 8</button>
    </div>

    <div id="story1" class="story">
      <h2>The Lonely Star</h2>
      <p>In the quietude of the cosmos, Lyra gleamed, a solitary diamond on an infinite, velvet cloth. She had no neighboring suns, no swirling stellar nursery to call home. Her five small planets, muted in her grand light, were her only companions, their orbits a silent, unchanging dance. Lyra ached, a deep, silent hum in her core, for a conversation, a gravitational pull of another star. She watched distant galaxies spin like slow, glittering pinwheels, imagining the unseen camaraderie within. One day, a single, fleeting photon, born from a star that had long since died light-years away, grazed her fiery surface. For a microsecond, Lyra felt it—a connection, however faint, a whisper from another. Then it was gone, leaving her to her beautiful, unending solitude.</p>
    </div>

    <div id="story2" class="story">
      <h2>Midnight Garden</h2>
      <p>The old iron gate, perpetually ajar, creaked a tired welcome. Elara stepped into the Midnight Garden, a place where time seemed to fold in on itself. Not a single bloom stirred in the gentle breeze, yet the air hummed with an invisible vibrancy. Moonlight, thick and silver, dripped onto the jade-green leaves of ancient ferns and highlighted the silent, dark pools of water.

No nightingale sang, no firefly danced, but Elara felt a profound sense of presence. The scent of unseen jasmine was heavy, almost intoxicating. She walked deeper, her steps muffled by moss, until she reached a clearing. There, a single, luminescent flower, unlike any she'd ever seen, pulsed with a soft, inner light. It wasn't just beautiful; it felt like a silent secret, shared only with the moon and the shadows. Elara sat, breathing in the quiet magic, content to simply exist in the heart of the Midnight Garden.</p>
    </div>

    <div id="story3" class="story">
      <h2>Whispers of the Sea</h2>
      <p>Elara, an old woman, sat on the driftwood, her eighty years attuned to the Whispers of the Sea. Each wave brought a forgotten tale. Today, she heard echoes of courage: the clang of a bell buoy, the cheer of sailors, a fisherman's quiet resolve.

As the sun set, the whispers turned melancholic. The waves spoke of loss: a sunken galleon's ghost, a lost message in a bottle. Then, a whisper of ancient love, a melody carried on currents. Elara smiled, knowing the sea was an eternal storyteller, its gentle breath always bringing new tales.</p>
    </div>

    <div id="story4" class="story">
      <h2>The Clockmaker’s Secret</h2>
      <p>Elias Thorne, a master clockmaker, guarded a profound secret in his bustling city shop. Tucked in his waistcoat was a tiny pocket watch, no bigger than a thimble, that didn't just tell time—it felt it. Each tick mirrored emotions: rapid for joy, slow for sorrow. It pulsed with the collective mood of the city.

One Tuesday, the watch spun wildly, vibrating against his ribs. Outside, the city stood frozen, looking up. Elias saw it too: an impossibly bright streak across the midday sky. The watch stilled, then ticked once, slow and deliberate. The fear and wonder of the moment, captured by his secret timepiece, resonated within him. Elias knew his watch was more than a peculiar device; it was a silent witness to time's true, unspoken pulse.</p>
    </div>

    <div id="story5" class="story">
      <h2>The Paper Town</h2>
      <p>Leo discovered The Paper Town in his attic—a miniature replica of his neighborhood, crafted entirely from paper. He saw a tiny paper version of himself inside his paper house, and to his astonishment, it moved.

Obsessed, Leo watched his paper self's daily life, from a paper dog barking to a paper sun setting. He'd tap the glass, and his paper self would subtly react. One morning, he found a tiny, folded note by the paper house's door. It read: "Are you watching?" A chilling thought struck Leo: was he the watcher, or merely a part of someone else's meticulously crafted paper world?</p>
    </div>

    <div id="story6" class="story">
      <h2>The Rainbook</h2>
      <p>Elara found The Rainbook in an old library: a leather-bound journal filled not with words, but with the unique watermarks of rain. Each page held the ghost of a downpour, a drizzle, or a misty whisper, seemingly containing the very essence of past storms.

On a parched, sunny day, Elara opened a page marked by fierce rain. As she traced its pattern, a single, fat droplet splashed onto the book, followed by the sound of rain outside. The heavens had opened. Elara realized The Rainbook wasn't just a memory; it was a promise.</p>
    </div>

    <div id="story7" class="story">
      <h2>Lantern of Wishes</h2>
      <p>Anna found the Lantern of Wishes tangled in kelp on the beach—intricately woven from glowing sea glass and silvery silk. It pulsed with a soft, internal light when held, humming gently. Anna made a quiet wish for clear skies, and the lantern's glow intensified, then dimmed. The next morning, the sky was flawless.

Over weeks, Anna's small, earnest wishes came true. Then, a terrible storm threatened her village. Anna clutched the lantern, her wish this time for everyone's safety. The lantern pulsed brighter than ever, a blinding light shooting upwards, piercing the churning clouds. A profound silence fell, the storm vanished. The Lantern of Wishes now glowed faintly, a steady, quiet reassurance, a true beacon of hope.</p>
    </div>

    <div id="story8" class="story">
      <h2>The Umbrella Tree</h2>
      <p>Elara always found peace under the Umbrella Tree in the city park. This colossal oak's canopy was so dense, it kept any rain from touching the ground beneath. More than just dry, the tree muffled city sounds, creating a quiet haven where secrets were whispered and solace found. Children laughed under its waterfalls of cascading rain, and lovers shared quiet moments. Elara realized its true magic one sweltering day: it offered a profound, leafy escape from everything, a silent guardian of peace in the heart of the storm.</p>
    </div>
  </div>

  <script>
    function showStory(id) {
      const stories = document.querySelectorAll('.story');
      stories.forEach(story => story.style.display = 'none');
      const selected = document.getElementById(id);
      if (selected) {
        selected.style.display = 'block';
      }
    }
  </script>
</body>
</html>


