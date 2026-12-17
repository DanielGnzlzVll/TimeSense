# TimeSense

A meal timer for kids. During a meal it reminds the child, out loud and on screen in Spanish, to keep eating because time is running out (for example "¡Vamos, a comer! Se está acabando el tiempo"), at a configurable interval (5 minutes by default).

## Use it

Open https://danielgnzlzvll.github.io/TimeSense/ (or `index.html`) in the browser of a tablet or phone placed at the table, tap **Empezar**, and leave the screen on.

- The voice uses the device's built-in speech synthesis (Spanish voice), so no server or speaker on the homelab is needed.
- On iPad/iPhone speech only works after a tap, which is why the first message is spoken when you press **Empezar**. Use **Probar voz** to check the volume.
- The screen is kept awake during the meal where the browser supports it.

## Settings (⚙️ Ajustes)

Saved in the browser:

| Setting | Default |
| --- | --- |
| Child's name (optional, used in the messages) | empty |
| Meal duration | 30 min |
| Warn every | 5 min |
| Voice and speed | first Latin American Spanish voice available |
| Say how many minutes are left | on |
| Warning phrases (one per line, rotated) | 4 phrases |
