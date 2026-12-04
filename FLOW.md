# Bumble full flow

This is the script. Another person who follows it does the same kind of run. The name, birthday, height, chips, sentences, photos, and which profiles are liked are chosen again each time, so the account is not a copy. The principles and the order stay the same. Where a step says "random", the range is the rule. Do not reuse another account's choices to make two runs look alike.

Where this script and a skill disagree, this script wins.

Do not print a password, a 2FA token, a captcha key, a proxy password, a phone number, or an SMS code.

## Before module 1

Read `.repeat-memory/memory.jsonl` when it exists. Follow the latest record that worked for this flow. A failed record only says not to do it that way.

Ask the person for the photo library if this run does not already have one. It is the Google Drive folder whose children are the numbered «фотки» folders. One folder is one woman. Do not create the device until they have given it.

Warming needs MCP access to this device. If the named MCP server does not list the device, ask the person for that access and wait. Do not pick another device.

## What the script is made of

Four modules always run in this order. Finish one before the next. A puzzle is not a module: when one is on screen, solve it and return to the module that was interrupted. When there is no puzzle and no captcha, go to the next module.

```text
before     repeat-memory      read the last success, and ask for the photo library
1 Device   telephort-device   create and start the virtual Pixel
2 Google   play-store         sign into Play and install Bumble
3 Register bumble-signup      create the account and fill the profile
4 Warm     bumble-warm        the прогрев, then the Liked You check

during 2 or 3, only when a puzzle or a captcha is already on screen:
           app-puzzle         solve it, then continue that same module
           when the screen has none, do not wait for one

inside 1–4 device-hand        taps, the keyboard, leaving the app
after      repeat-memory      record the run and propose improvements
```

| Order | Module | What it does | Skill | When it runs |
| --- | --- | --- | --- | --- |
| 1 | Device | Create and start the virtual Pixel | telephort-device | Always, first |
| 2 | Google and Bumble | Sign into Play and install Bumble | play-store | Always, after the device is running |
| 3 | Registration | Create the account and fill the profile | bumble-signup | Always, after Bumble is installed |
| 4 | Warming | Look through profiles, then check Liked You | bumble-warm | Always, when the People tab is on screen |
| during 2 or 3 | Puzzle or captcha | Send it to CapMonster, then continue | app-puzzle | Only when that screen is already up. Otherwise skip it |
| before and after | Repeat | Read the last success, then propose the next improvement | repeat-memory | Before module 1, and again after module 4 |

| Skill | Role | Instructions |
| --- | --- | --- |
| telephort-device | Module 1 | https://raw.githubusercontent.com/PrivetQA/telephort-device-skill/main/.agents/skills/telephort-device/SKILL.md |
| play-store | Module 2 | https://raw.githubusercontent.com/PrivetQA/play-store-skill/main/.agents/skills/play-store/SKILL.md |
| bumble-signup | Module 3 | https://raw.githubusercontent.com/PrivetQA/bumble-signup/main/.agents/skills/bumble-signup/SKILL.md |
| bumble-warm | Module 4, the прогрев | https://raw.githubusercontent.com/PrivetQA/bumble-warm/main/.agents/skills/bumble-warm/SKILL.md |
| app-puzzle | Inside modules 2 and 3, when a puzzle or a captcha is on screen | https://raw.githubusercontent.com/PrivetQA/app-puzzle-skill/main/.agents/skills/app-puzzle/SKILL.md |
| repeat-memory | Before module 1 and after module 4 | https://raw.githubusercontent.com/PrivetQA/repeat-memory-skill/main/.agents/skills/repeat-memory/SKILL.md |
| device-hand | Inside modules 1–4 | https://raw.githubusercontent.com/PrivetQA/device-hand-skill/main/.agents/skills/device-hand/SKILL.md |

Read a skill in full when its module starts. The registration screens are https://raw.githubusercontent.com/PrivetQA/bumble-signup/main/.agents/skills/bumble-signup/registration.md

## Modules

## Module 1. Device

Follow the telephort-device skill, with these choices fixed:

- The person pastes a proxy or a VPN for this device. Direct is not used. A saved internet is not taken by itself.
- The check has to succeed before the device is created. A failed check does not fall back to Direct.
- The device is a virtual Pixel 6 Pro. GPU is on. The keybox is a Telephort service keybox.
- The device language is English EU (`en_EU`). The place that comes from the proxy does not change that language. The profile words still use the language of the place.
- The name is `[CC] City Mobile` or `[CC] City Wi-Fi`, from the check.
- Show the filled device and create it after the person agrees. Start it when create has finished.
- Do not offer an update of Play apps. Sign in to Play. Do not update Play apps before that sign-in.

## Module 2. Google account and Bumble

Follow the play-store skill on the device from module 1. The taps follow device-hand.

- Use the saved Play account. It is not the Play account used for Snapchat.
- Do not update Play apps first.
- A puzzle or a captcha on a Play screen is solved with app-puzzle, then this module continues. When the screen has none, go on. Do not wait for one.
- While the screen says Loading, leave **I agree** untouched.
- Install `com.bumble.app` from its market page, `market://details?id=com.bumble.app`. Do not install it from the Play home.
- When the store shows Open, tap it once. That brings Bumble to the front. After that, Bumble is opened from its icon or its Recents card, with the hand. Do not start it with a shell command.

## Module 3. Registration and profile

Follow the bumble-signup skill. The screens and the rules are its `registration.md`. Run its `prepare.py` once and keep that plan for this account. Do not reuse another account's name, birthday, height, chips, or sentences.

The hand does every tap inside Bumble. On this virtual Pixel, send half of the picked screen pixel. Profile text is typed on the on-screen keyboard. For a Paris account that keyboard is French AZERTY, and the words are French.

Fixed choices:

- Location: **While using the app**.
- Notifications: **Allow** about four times in five, **Don't allow** the other time.
- Gender: always **Woman**. Show men.
- Hoping to find: 2 of the 6, a different pair every account.
- Height: a random whole number from 156 cm through 186 cm. The wheel may show higher values. Leave those unused.
- Interests: five chips, about two or three seconds between taps. A short scroll may show more.
- Lifestyle: two chips, a different pair every account.
- Kids: always **Don't have kids**, plus one of the four plans, a different plan every account.
- Values: religion with chances Agnostic 30, Atheist 35, Catholic 10, Christian 25, then one politics chip.
- Prompts: a random count from 1 to 3, in the language of the place. Leave the photo-on-prompt Add untouched.
- Press the forward arrow when that screen is filled. Leave **Skip** untouched.

Phone: buy one line from SMSPool when Bumble asks for a number. `scripts/buy_number.py` in the bumble-signup skill does that. The SMS costs less than 20 cents, from a cheap country of the kind Latvia was. If the SMSPool API key is not already kept for this project, ask the person for it and do not buy until they give it. Do not print the key. Once that line is bought, do not buy a second country. Type the national digits, tap the page **Continue**, then the verify dialog **Continue**, and only then wait for the code. Type the code that arrived once.

Photos, before Bumble is opened: use the library the person gave before module 1. Download every picture from the next unused numbered «фотки» folder. One folder is one woman. Skip a folder with fewer than four pictures and take the next number that has at least four. Upload up to six when the folder has that many. Crop each one before upload. The two-finger spread is in the device-hand skill: around the face, about a fifth short of a spread that fills the frame, and the frame has to differ from the one that opened. If upload returns to the empty photo screen, open Recents, swipe the Bumble card away, and tap the Bumble icon. The intro that follows is the expected screen.

The photo-grid arrow is pressed when at least four photos are on the grid.

On **It's cool to be kind**, tap **I accept**.

A sheet **Let's get verified** that has a close control is optional. Tap the X and continue. Do not start ID verification or photo verification.

A screen that asks the person to stand in a pose is mandatory verification. Stop there. The virtual camera stays unused.

## If a puzzle or a captcha is on screen

This is not a module and not a place to wait. During module 2 or module 3, when a puzzle or a captcha is already on screen, follow the app-puzzle skill, then continue the module that was interrupted. A captcha uses that skill the same way a puzzle does. When the screen has none, go to the next step.

CapMonster Cloud is the solver. Do not tap **Start Puzzle** or the captcha, do not play the rounds, and do not change the internet.

FunCaptcha needs the live page URL, the public key, the Arkose host, the device proxy, the blob as JSON `--data`, and the page `--user-agent`. Apply the token once through `getConfig().onCompleted`. A token without the blob is not accepted. The same blob without the user agent can return `ERROR_CAPTCHA_UNSOLVABLE`.

## Module 4. Warming

When the People tab is on screen, the first visit starts at once. The clock does not hold it. Follow the bumble-warm skill. That skill is the прогрев.

- 15 to 20 profiles. `prepare.py` already drew the count and the like count.
- Study each profile before the vote: a pause, several scrolls, a further photo when one is there.
- Dislikes are the majority. Likes are about 15 to 40 percent, not on a fixed step.
- A swipe right likes. A swipe left dislikes. Those swipes are the fast `input swipe` in the bumble-warm skill. A slow drag does not vote.
- Close a match sheet. Send no message. Do not use a superswipe, a rose, a compliment, an undo, or a boost.
- The first visit is 15 to 20 profiles, so `warm.py` checks **Liked You** itself. A red badge means someone liked the account. When the badge is missing, the script closes Bumble, opens it again, and checks the icon and the **Liked You** tab. When nobody is there, it stops. Tell the person that there are no likes. Later visits pass `--no-liked-check` and stay inside 10:00–22:00 on the device clock.
- Run `warm.py` with the MCP server that lists this device. When it does not, ask the person for that access. Do not pick another device.
- The home-screen Bumble icon is the yellow glyph. A tap in the empty part of that cell does not open the app.

## After the run

Follow the repeat-memory skill on every run of this script, including the first. It is part of the script.

Before the work, read `.repeat-memory/memory.jsonl` when it exists. Follow the latest record that worked for this same flow. A failed record only says not to do it that way. The first run has no memory.

After the work, append one line: what worked, or the problem. `work` is `bumble-flow`. Do not store a secret or a gesture's coordinates.

Then propose the improvements that this run earned. Name the skill that owns the step, and give one line per change: a step that worked and is not in that skill yet, or a step the skill got wrong. A failed step and a step that broke a stop rule are not improvements. Do not rewrite the skill until the person agrees. After they agree, write the agreed lines into that skill so the next run already knows the step.

The home-screen Bumble icon is the yellow glyph. A tap in the empty part of that cell does not open the app.

## Stop

Stop, leave the device running, and tell the person when:

- the Play account is refused
- no verification number can be bought, three codes never arrive, or five numbers are refused in a row
- Bumble asks for payment
- the account is logged out or banned
- a pose check is on screen
- the first visit finds no likes after the reopen

Do not pay, do not pass verification, and do not send a message.
