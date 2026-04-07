# QA Manual Test Plan — LivesManager Hotfix

Branch: `hotfix/fix-lives-manager`  
Target: `develop`

---

## Setup

- Test on a real device build (not Unity Editor)
- Before each test: open **Live System Debugger → Reset Lives**
- Default state after reset: **5/5 lives, no infinite, timer inactive**

---

## 1. App Restart Does Not Grant an Extra Life (Critical)

These tests cover the main regression bug: restarting the app after a life was
recovered was granting one extra life.

### Test 1A — Natural timer fires, then restart

1. Spend 1 life → **4/5**
2. Force-quit the app
3. Wait 30+ minutes
4. Open the app

**Expected:** Lives = **5/5** (exactly +1 life, not +2)

---

### Test 1B — Cheat reduces timer to zero, then restart

1. Spend 1 life → **4/5**
2. Use **Timer -10 min** three times (total -30 min) → app grants a life automatically → **5/5**
3. Spend 1 life → **4/5**
4. Force-quit immediately
5. Open the app

**Expected:** Lives = **4/5**, timer restarted at 30 min, no extra life granted

---

### Test 1C — Long offline, multiple lives recovered at once

1. Spend 3 lives → **2/5**
2. Force-quit the app
3. Wait 65+ minutes (enough for 2 full recovery intervals)
4. Open the app

**Expected:** Lives = **4/5** (exactly +2), timer shows ~25 min remaining for the 5th life

---

### Test 1D — Exactly one interval offline

1. Spend 1 life → **4/5**
2. Force-quit the app
3. Wait exactly 30 minutes
4. Open the app

**Expected:** Lives = **5/5**, no overshoot

---

## 2. Timer Cheat Buttons

### Test 2A — Buttons reduce timer incrementally

1. Spend 1 life → **4/5**, timer starts at 30:00
2. Tap **Timer -5 min** → timer should show ~25:00
3. Tap **Timer -1 min** → timer should show ~24:00

**Expected:** Each tap reduces the displayed timer by the correct amount

---

### Test 2B — Cheat brings timer to zero and grants a life

1. Spend 1 life → **4/5**
2. Tap **Timer -10 min** three times

**Expected:** Life is granted automatically → **5/5**, timer resets to 30:00

---

### Test 2C — Cheat has no effect at max lives

1. Ensure lives = **5/5**
2. Tap **Timer -10 min**

**Expected:** Nothing changes — no crash, no life added

---

### Test 2D — Cheat has no effect during infinite lives

1. Tap **Earn 1h Infinite Life**
2. Tap **Timer -10 min**

**Expected:** Nothing changes — timer shows infinite lives remaining, not recovery timer

---

### Test 2E — Cheat then restart recalculates correctly

1. Spend 1 life → **4/5**
2. Tap **Timer -5 min** (timer should show ~25 min)
3. Force-quit the app
4. Open the app immediately

**Expected:** Lives = **4/5**, timer shows ~25 min remaining (not reset to 30 min)

---

## 3. Infinite Lives

### Test 3A — Infinite fills lives on grant

1. Spend 2 lives → **3/5**
2. Tap **Earn 10m Infinite Life**

**Expected:** Lives instantly fill to **5/5**, infinite timer starts counting down

---

### Test 3B — Infinite expires, recovery does not start if at max

1. Spend 0 lives (stay at **5/5**)
2. Tap **Earn 10m Infinite Life**
3. Wait 10 minutes for infinite to expire

**Expected:** Lives stay at **5/5**, recovery timer does NOT start (already at max)

---

### Test 3C — Infinite expires, then spending a life starts recovery

Continuing from Test 3B after infinite has expired:

1. Spend 1 life → **4/5**

**Expected:** Recovery timer starts counting down from 30:00

---

### Test 3D — Infinite expires during app background

1. Tap **Earn 10m Infinite Life**
2. Force-quit the app
3. Wait 10+ minutes
4. Open the app

**Expected:** No infinite lives, lives = **5/5**, no extra lives granted

---

## 4. Background / Foreground (Pause & Resume)

### Test 4A — App paused, timer continues on resume

1. Spend 1 life → **4/5**, timer at 30:00
2. Send the app to background for 5 minutes (do not force-quit)
3. Bring the app back to foreground

**Expected:** Timer shows ~25 min remaining (5 minutes deducted)

---

### Test 4B — App paused long enough to recover a life

1. Spend 1 life → **4/5**
2. Send the app to background for 31+ minutes
3. Bring the app back to foreground

**Expected:** Lives = **5/5** (life was recovered while paused)

---

## 5. Timer Display (RemainingTimeString)

### Test 5A — Display at each state

| State | Expected display |
|-------|-----------------|
| 5/5 (max lives) | `Full` |
| 4/5, 25 min 30 sec remaining | `25:30` |
| 4/5, 1 hour+ remaining | `>1 hr` |
| 4/5, 2+ hours remaining | `>2 hrs` |
| Infinite lives active | Shows infinite lives countdown, not recovery timer |

> To force a 1h+ timer: set `MinutesToRecover = 90` in the Inspector, reset lives,
> spend 1 life.

---

## Priority

| Priority | Tests |
|----------|-------|
| Critical | 1A, 1B, 1C, 1D |
| High | 2A, 2B, 2C, 2D, 2E |
| Medium | 3A, 3B, 3C, 3D |
| Low | 4A, 4B, 5A |