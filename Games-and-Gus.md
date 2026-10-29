# Games and Gus

Gus is the app's mascot: a paper-cut raccoon. He can keep you company in a corner of the results grid (**Settings -> Mascot**: Companion, Cameos or Off, and how talkative he is), and he stars in the **Games** panel, opened from **Menu -> Games**.

The post-based games use real e621/e6AI posts, fetched through the same rate-limited backend as the rest of the app. They respect your rating settings and your blacklist.

## Gus games

- **Pocket Gus** - a Tamagotchi-style Gus. Feed him, groom him, bathe him, play with him, clean up after him and put him to bed. His hunger, hygiene, fun and energy drain in real time, even while the app is closed. Neglect makes him grumpy and eventually sick, and medicine plus proper care brings him back. He never dies. His room follows your clock (day, dusk, night), and now and then someone peeks in through the window. In adult mode with Explicit enabled he also has a Horniness meter.
- **Talk to Gus** - chat with him. Ask him things, flirt, play Truth or Dare or Would You Rather, vent, or ask him to find posts ("show me red foxes and wolves without humans"). He remembers your name, your likes and dislikes and things you tell him. In the post viewer, **Share with Gus** sends him the post and he reacts to what's in it, based on its tags.

### Is Gus an AI?

**No.** Talk to Gus doesn't use an LLM, ChatGPT, or any online AI service. He's built from hand-written rules and lines, plus a small Markov-chain "babbler" that remixes phrases, and it all runs locally on your machine. Nothing you type to him is sent anywhere. The only network requests he makes are ordinary e621 API calls: searching posts, counting a tag's posts, or picking a post to show you.

His memory (your name, likes, facts, and optionally phrases he learns from you) is stored locally with the rest of the app's data. The **Forget** button in the chat's header wipes it (name, likes, affection, learned lines).

His spicier lines only appear in adult mode with the Explicit rating enabled.

## Post games

- **Tagdle** - which tag has more posts? A daily puzzle plus endless mode.
- **Score Sniffer** - does the next post have a higher score or more favorites? Keep the streak alive.
- **Whodunnit** - who drew this? Four names, ten posts.
- **Who's That Floof?!** - name the species before the blur clears. Faster is worth more.
- **Enhance!** - starts zoomed way in. Every wrong guess pulls the camera back.
- **Horny Jail or Sunday School** - a blurred post and its tags: safe, questionable, or explicit?
- **Tag Hopper** - hop from one tag to another through shared posts. A daily puzzle plus endless mode.
- **Sus** - three posts share a tag. Spot the impostor.
- **Time Machine** - when was this uploaded? The closer the year, the more points.
- **Tag Bingo** - claim posts for the squares on your card. First line in the fewest posts wins.

Your best scores are kept locally.
