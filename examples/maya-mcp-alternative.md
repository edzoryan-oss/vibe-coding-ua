# A Maya MCP alternative for animators who want editable keys

[Українською](#ua) · [Watch the shot comparison](https://www.youtube.com/watch?v=30UywxjUVDM)

I’m Iehor Mykhailov, a 3D animator and rigger. I built and sell [Maya AI Studio](https://aistudio3d.site/). This is a breakdown of my own test in Autodesk Maya, written with AI assistance.

## One second of footage, about 90 minutes of prompting

I wanted to find out how much of a performance I could recover from a short reference clip while keeping the animation on the character’s own controls. I supplied the rig and footage, directed the passes and compared the result with the original. ChatGPT worked through Codex to inspect the rig and set editable keys in Maya.

In the [side-by-side demo](https://www.youtube.com/watch?v=30UywxjUVDM), watch the broad movement first. Then scrub just the final six frames and follow the eyes. That’s where I’d pick up the controls myself. Matching the head pose still leaves a decision about when the character’s attention shifts.

## Try a small test on your own rig

Use a copy of a shot and reference material you’re allowed to share. Local chat history is searchable by scene, but prompts, frames and relevant scene data can go to OpenAI.

1. **Inspect first.** Select the rig and choose Review. Try this prompt.

   > Find the head, neck and eye controls on the selected rig. List their keyable channels and any aim constraints. If you can’t identify a control, flag it. Leave the scene unchanged.

2. **Check the answer.** Compare the names with the Outliner and the channels with the Channel Box. If the eyes follow an aim target, identify its space before touching any keys.
3. **Block a short pass.** Attach a reference, check the frame rate and enable edits with a backup. Ask for a narrow change.

   > On a new animation layer, block only the head turn in this clip. Key the starting pose, the fastest part of the turn and the settle. Preserve the base layer. Stop if the rig won’t support that setup.

4. **Judge the performance.** Mute the new layer to compare the original. Play at speed, then step through the last six frames. Mark when the gaze changes direction and when the head settles. Adjust those beats separately. If the reference hides the eyes, treat their timing as an artistic choice.

For a repeatable check, ask for a button that selects the verified head and eye controls. Test it on a second rig namespace before reusing it. The same panel accepts text or voice for rigging, skinning, custom tools and silent MP4 playblasts.

## Setup and cost

Extract the ZIP, drag the installer into an empty Maya viewport, click **Install** and sign in with your own ChatGPT account with Codex access. The installer handles Codex automatically. You don’t need to write code, supply an API key or configure an MCP server.

[Setup and examples](https://aistudio3d.site/) · [Buy on itch.io for $11 once](https://aistudio3d.itch.io/maya-ai-studio)

Version 0.5.21 runs on Windows x64. I tested Maya 2025 on Windows 11. Compatibility with Maya 2023, 2024, 2026 and 2027 is preliminary. Maya and ChatGPT access are separate.

<a id="ua"></a>

## Як перевірити анімацію за відеореференсом у Maya

Я Єгор Михайлов, 3D-аніматор і рігер, автор платного плагіна [Maya AI Studio](https://aistudio3d.site/). Цей розбір власного експерименту я підготував за допомогою ШІ.

Для тесту я взяв одну секунду відео й готовий ріг. Я задавав напрямок роботи та порівнював результат із референсом. Через Codex асистент перевіряв ріг і створював ключі на його контролах. На роботу із запитами пішло приблизно 90 хвилин. У [відеопорівнянні](https://www.youtube.com/watch?v=30UywxjUVDM) видно загальний рух. В останніх шести кадрах я б вручну доопрацював погляд.

### Як повторити перевірку

1. Відкрий копію сцени, виділи ріг і ввімкни Review. Попроси знайти контроли голови, шиї та очей, вказати доступні канали й обмеження без змін у сцені.
2. Звір назви в Outliner, а канали в Channel Box. Якщо очі дивляться на ціль, перевір, у якому просторі вона рухається.
3. Додай референс і перевір частоту кадрів. Увімкни редагування з резервною копією. Попроси створити на окремому шарі три ключові пози повороту голови й зберегти базову анімацію.
4. Вимкни та ввімкни шар, порівняй рух у реальному часі. Покадрово перевір, коли змінився напрямок погляду й коли зупинилась голова. Ці моменти можуть припадати на різні кадри.

Розпакуй архів, перетягни інсталятор у порожню сцену Maya, натисни **Install** і ввійди у власний ChatGPT із доступом до Codex. Інсталятор налаштує Codex автоматично. Писати код, вводити API-ключ і налаштовувати MCP вручну не потрібно.

Історія чатів зберігається локально. Запити, кадри й частина даних сцени можуть передаватися OpenAI. Використовуй матеріали, які маєш право передавати.

[Сторінка плагіна](https://aistudio3d.site/) · [Придбати на itch.io за $11 одноразово](https://aistudio3d.itch.io/maya-ai-studio) · Windows x64, перевірено в Maya 2025 на Windows 11.
