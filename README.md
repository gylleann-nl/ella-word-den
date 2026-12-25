# Ella's Word Den

A unicorn-themed picture word app for Ella (5) to learn **Svenska**, **English** and **中文**. It's a web page with no build step and no dependencies. Every picture is hand-drawn in code (`art.js`), so there are no emoji.

Live at https://gylleann-nl.github.io/ella-word-den/

## What's inside

- **Home screen made for kids:** big picture buttons with short labels in her chosen language, a row of bubbles that fill up as she earns today's heart, one big Play button, and four round language buttons. Grown-ups is the small gear at the top (press and hold).

- **Language switch:** on the home screen and in Words. Pick 中文, Svenska or English to practise one language, or Mix to get all three (Mix in games is about half Chinese).
- **Words:** 19 decks, about 210 words and phrases, grouped into categories:
  - Talking at school: school phrases
  - Yummy food: fruit, food, Singapore food (chicken rice, satay, mooncake...)
  - Animals and nature: animals, outside
  - Me and my family: Ella's things, my body, people (including mormor, morfar, farmor, farfar), feelings
  - Days and time: my day, days of the week
  - School and Singapore: school, around Singapore (MRT, otter, red packet...)
  - Sweden: in Sweden (fika, midsommar, sommarstuga...), winter and Christmas (pulka, tomten, pepparkaka...)
  - Colours, shapes and numbers
  - Chinese characters: picture characters like 日 月 山 水
- **School phrases:** 16 everyday sentences for K2 in all three languages, like 老师好 (Hello, teacher), 我可以去厕所吗？ (Can I go to the toilet?) and 我不明白 (I don't understand). They work in Words, Listen & find, Say it and voice recording.
- **Write:** trace by finger, stroke by stroke, starting at the green dot and following the arrow. Five sets: 26 Chinese characters (一 二 三 十 人 大 小 口 日 月 山 上 下 中 木 火 水 工 土 王 天 子 女 目 田 门), lowercase abc and capital ABC on handwriting lines, the Swedish letters å ä ö, and the numbers 0 to 9. Show me animates the writing order.
- **Stories:** 13 picture stories. Eight are set in Swedish everyday life and Singapore (Ella flyger till Singapore, Midsommar hos mormor, Björnen Bo i skogen, Vinter i Sverige, Ellas födelsedag, Var är Sigges boll?, Grodan Greta och regnet, I skogen med farfar). Five are Chinese stories that put Chinese first (过年了, 中秋节, 熊猫圆圆, 上学第一天, 小猴子摘桃子). Tap any word to hear it, or the speaker for the whole line. The language switch picks Swedish, English, Chinese or all three.
- **Word of the day:** a new word on the home screen every day, in the chosen languages.
- **Count:** count fruit and animals (tap each one to count out loud), or add two groups together, with numbers spoken in Swedish, English or Chinese.
- **Memory:** turn over cards to find pairs. In one language she matches a picture to its word. In Mix she matches the Swedish word to the Chinese word.
- **Games:** Opposites (big/small, hot/cold, day/night...), What comes next? (shape and colour patterns), My day (put the day in order, from waking up to going to school at 08:15 and bedtime), Shapes, Feelings and Days of the week.
- **More English in Phonics:** Spell it (tap letters to spell the word under a picture), Sentences (read "The cat is on the bed." and tap the right picture) and Rhymes (cat/hat, bee/tree).
- **Ella's own words** (in Grown-ups): add a photo of something from her life plus its name in all three languages. It becomes the "Ella's things" deck in Words and the games.
- **Listen & find:** hear a word, tap the right picture. Play one deck, a whole category, or everything. After two wrong taps the word is said in Swedish as a hint, then in Chinese again.
- **Say it:** hear the word, record yourself saying it, then hear yourself and the model.
- **Colouring:** pick a picture, hear its name, then colour it in. Every page is a little scene (sun, cloud, grass and flowers), and 32 favourites have bigger full-body pictures: unicorn, dog, cat, rabbit, pig, panda, lion, elephant, monkey, tiger, cow, horse, zebra, fox, reindeer, mouse, teddy, duck, bird, hen, chick, bee, ladybird, butterfly, fish, frog, octopus, crab, otter, dragon, cake and ice cream. The language switch is on the colouring page too. Tapping a colour says the colour's name, so she learns colours too. Magic fills in the real colours, and pictures are remembered.
- **Phonics (English):** letter sounds, blending (c · a · t → cat), reading words under a picture, and tricky words (the, is, said...).
- **Daily streak and Reward Jar hearts:** every 10 words she gets right (in any game), a finished colouring, a written character or a finished story earns a heart for her Reward Jar, up to 1 a day. The home screen shows her streak, today's progress and the last 7 days. In Grown-ups you see how many hearts to add to the Reward Jar in the Savings Tracker, and tap a button once you've added them.
- **Stickers:** every 5 stars unlocks a new sticker, unicorns first.
- **Grown-ups** (press and hold): progress per language, settings, and **record your own voice** for any word or letter sound. Recordings stay on the device and are used instead of the device voice.

Words she finds harder come up more often in the games.

## Adding a picture

Open `art.js` and add a drawing to `ART`, on a 100 × 100 grid. Then use its name as the picture of a word in `index.html`.

## Tips

- The device voice for Chinese and Swedish depends on the phone or tablet. On iPad, install better voices under Settings → Accessibility → Spoken Content → Voices.
- Single letter sounds from the device voice are rough. Recording your own in Grown-ups makes phonics much better.
