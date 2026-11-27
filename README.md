<p align="center">
  <img src="app/src/main/ic_launcher-playstore.png" width="140" alt="Delivery Rush logo">
</p>

<h1 align="center">Delivery Rush 🛵</h1>

<h3 align="center">by Priel Krishtal</h3>

<p align="center">
  A 3-lane obstacle-dodging game for Android, written in Kotlin.<br>
  You're a delivery rider weaving through traffic. Dodge the cars, keep your hearts.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/UI-XML%20Views-22B8DF" alt="XML Views">
  <img src="https://img.shields.io/badge/Afeka-HW1-orange" alt="HW1">
</p>

---

## 📸 Screenshots

<table align="center">
  <tr>
    <td align="center">
      <img src="screenshots/Screenshot_full_life.png" width="230" alt="Gameplay with full lives"><br>
      <b>Gameplay</b><br>
      <sub>Cars come toward the rider at a constant speed. 3 hearts = full lives.</sub>
    </td>
    <td align="center">
      <img src="screenshots/Screenshot_crash.png" width="230" alt="Crash"><br>
      <b>Crash</b><br>
      <sub>Hitting a car shows a Toast, vibrates the phone and removes a heart.</sub>
    </td>
    <td align="center">
      <img src="screenshots/Screenshot_game_reload.png" width="230" alt="Game over and new round"><br>
      <b>Game Over → New Round</b><br>
      <sub>After the 3rd crash the road clears and a new round starts with 3 hearts.</sub>
    </td>
  </tr>
</table>

---

## 🔄 Activity Lifecycle

Only the callbacks the game needs are overridden:

| Callback | What happens |
|---|---|
| `onCreate` | Load the layout, find the views, create the `GameManager`, connect the buttons |
| `onStart` | The screen is visible → the game loop starts |
| `onStop` | The screen is hidden (Home, another app, screen off) → the game loop stops, so nothing runs in the background |

---

<p align="center">Afeka College of Engineering · Mobile UI Development · HW1</p>