# 🎁 Sistema de Bônus

## 📌 Tipos suportados

* command
* item
* money
* effect
* sound
* title
* actionbar
* firework
* message

---

## 📄 Exemplo

```yml
bonuses:
  vip:
    chance: 2.0
    cooldown: 30
    broadcast: false
    rewards:
      - type: command
        value: "give %player% diamond 1"
      - type: sound
        value: "LEVEL_UP"
      - type: title
        title: "&aBONUS"
        subtitle: "&fRecompensa"
```

---

## ⚙️ Funcionalidades

* Chance individual
* Cooldown por jogador
* Permissão
* Broadcast opcional
