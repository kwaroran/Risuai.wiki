# Lorebook
<img src="https://github.com/kwaroran/RisuAI/assets/116663078/721caabf-ecea-4be2-869b-3538fb21c252" width="800" />

Lorebook is a place to place other characters, events, user's data and other additional information.

each entry of Lorebook is called `lore`. lore activates when one of the activation key is in the recent chat.
use of the activation key reduces unnecessary tokens, so you can use more memory.

# Writing Lore

Lore has four main things to write. `Name`, `Activation Keys`, `Insertion Order`, `Prompt`
 - Name: a name of the lore, it doesn't effects AI, only used for display.
 - Activation Keys: the activation keys of the lore. seperated by commas.
 - Insertion Order: Insertion order of the lore. if there is multiple lores, higher value = higher impact on AI
    - We recommend keeping it 100 if you don't know what are you doing.
 - Prompt: Prompt of the lore. if the lore is activated, the key would be

---

This is a example of a complete lore:

![image](https://github.com/kwaroran/RisuAI/assets/116663078/2896f473-0527-4957-a320-4b6defce25c9)

In this example, we used "hara, idol" as `Activation Keys`. this means every time `hara` or `idol` is apperared in the chat, hara's prompt (information) would be inserted.