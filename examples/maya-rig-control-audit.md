# Maya automation with Python and ChatGPT — audit a rig before editing

[Українською](#ua) · [Wing rig walkthrough](https://aistudio3d.site/maya-ai-rigging/) · [Reusable locator tool](https://aistudio3d.site/maya-automation/)

Two characters in the same Maya shot can both have a control called `hand_L`. Before I ask an assistant to key a wrist, I want to see which transform I selected, whether its rotation is locked, and what is already driving it.

I’m Iehor Mykhailov, an animator and rigger. I built and sell [Maya AI Studio](https://aistudio3d.site/) on [itch.io](https://aistudio3d.itch.io/maya-ai-studio). This example was written with AI assistance. The Python check below works independently of the plugin and makes no scene edits.

## Try the check

On a copy of your shot, select the transform controls in the Outliner. Paste the code into a Python tab of Maya’s Script Editor and run it. Read the output in the history pane. Avoid sharing logs containing confidential asset names.

```python
import maya.cmds as cmds

def inspect_controls():
    controls = cmds.ls(selection=True, long=True, type="transform") or []
    if not controls:
        print("Select transform controls in the Outliner first.")
        return
    for node in sorted(set(controls)):
        print("\n" + node)
        for prefix in ("translate", "rotate"):
            for axis in "XYZ":
                plug = node + "." + prefix + axis
                if not cmds.objExists(plug):
                    print(plug, "missing")
                    continue
                incoming = cmds.listConnections(
                    plug, source=True, destination=False, plugs=True
                ) or []
                print(plug, "locked", cmds.getAttr(plug, lock=True),
                      "keyable", cmds.getAttr(plug, keyable=True),
                      "settable", cmds.getAttr(plug, settable=True),
                      "input", incoming)

inspect_controls()
```

## What to look for

- Compare the full paths printed above the channels. A matching short name is insufficient to identify a control.
- A locked axis may be intentional. Leave it locked and check the intended control or space switch.
- A keyable channel can still have an incoming connection. Check whether the source is an animation curve, a constraint or a utility node. This snippet reports only immediate inputs.
- A settable channel is not permission to edit a referenced asset. Follow the rig owner’s instructions.

**Verification scope.** Checked with mocked Maya commands for an empty selection, duplicate short names, repeated paths, missing attributes and incoming plugs. No in-Maya execution test of this snippet yet.

## Ask for a second opinion

In Maya AI Studio, select the same controls and use Review mode.

> Compare the two selected controls by full DAG path. Which rotation channels are locked, which are already driven and which have no incoming connection? Flag uncertainties. Leave all connections, keys and locks unchanged.

Compare the response to the printed report. A discrepancy is a reason to inspect the channel in the Node Editor before making changes.

[Using ChatGPT inside Maya 2025 as a Maya MCP alternative](https://aistudio3d.site/maya-mcp-vs-codex/)

<a id="ua"></a>

## Як перевірити контролери рига в Maya

У копії сцени виділіть контролери в Outliner. Запустіть приклад у вкладці Python редактора скриптів Maya. Плагін для цієї перевірки не потрібен.

Скрипт показує повний шлях до кожного трансформа, блокування осей, доступність ключів і безпосередні вхідні зв’язки. Переконайтеся, що виділили потрібного персонажа. Якщо каналом керує інший вузол, простежте зв’язок у Node Editor. Не знімайте блокування автоматично.

Логіку прикладу перевірено на імітації команд Maya. У самій Maya цей фрагмент ще не запускали.

[Перевірка крила](https://aistudio3d.site/uk/maya-ai-rigging/) · [Автоматизація Maya](https://aistudio3d.site/uk/maya-automation/)
