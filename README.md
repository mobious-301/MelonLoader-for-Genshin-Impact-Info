# MelonLoader for Genshin Impact (Research Notes)

This document collects historical information and resources related to running **MelonLoader in Genshin Impact**.  
Most of these methods only work on **specific old versions of the game** and are mainly preserved for **research and reverse-engineering reference**.

---

# 1. Genshin Impact 4.0.1 DebuggerMode + MelonLoader

A  video demonstrates that **Genshin Impact 4.0.1** can load a modified version of MelonLoader.

Video reference:

Genshin 4.0.1 DebuggerMode + GC Task  
https://www.youtube.com/watch?v=_72uKydXK3g


This indicates that the game was successfully initialized with a **custom MelonLoader build**.

---

# 2. Special MelonLoader Version for Genshin Impact

A custom MelonLoader build was created by **azzu** specifically for Genshin Impact.

Tutorial reference:

Getting started with Melon!  
GI Tutorials (GameBanana)

https://gamebanana.com

---

# 3. Older Method (Genshin 3.3)

Documentation:

https://docs.google.com/document/d/1HgYz5C4vsB377Au8zyZ9fWqi8RwBhpcL61vHGVyvrMQ

Required MelonLoader build:

Melon34  
https://www.mediafire.com

These instructions describe how to run MelonLoader with **Genshin Impact 3.3**.

---

# 4. Example MelonLoader Mods

Some MelonLoader mods for Genshin Impact were distributed on GameBanana.

Examples:

DiXiao MelonLoader Mod  
https://gamebanana.com

Cybertron's Melon Mod Mayhem Collection  
https://gamebanana.com

These mods demonstrate that **MelonLoader-based modding was experimentally possible on certain builds**.

---

# 5. Early Experimental Projects

Several GitHub repositories attempted to adapt MelonLoader for Genshin Impact.

### 5.1 MelonLoader-YuanShen

Repository:

https://github.com/kagurazakasanae/MelonLoader-YuanShen

Description:

Modified version of MelonLoader that allows loading custom mods into YuanShen (Genshin Impact).

Archive:



Approximate age: ~6 years

---

### 5.2 MelonLoader-GenshinImpact

Repository:

https://github.com/BiosNod/MelonLoader-GenshinImpact

Description:

Universal mod loader for Unity games compatible with **Il2Cpp and Mono**, adapted for Genshin Impact.

Approximate age: ~4 years

---

# 6. Technical Notes

Key characteristics of Genshin Impact:

- Unity engine
- IL2CPP runtime
- x64 architecture
- Anti-cheat protection

Because of these protections, **standard MelonLoader builds cannot normally run on the game**.

Successful experiments typically require:

- custom loader modifications
- specific game versions
- debugger mode
- disabled or bypassed anti-cheat

---

# 7. Disclaimer

This document is intended for:

- historical reference
- reverse engineering research
- Unity modding study

Compatibility with modern versions of Genshin Impact is **not guaranteed**.

Most modern modding for Genshin Impact instead relies on tools such as:

- 3DMigoto
- shader injection
- asset replacement
