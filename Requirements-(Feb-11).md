### 1. Add a master volume slider (done)

### 2. Add a filter to webcam heart rate monitor, smoothing function.

### 3. Plot the data for comparing webcam and pulse sensor, correlation.

### 4. Switch button, auto-next, pause/resume.
 * Switch button: Maximum penalty (Done)
 * Auto-next: Depends on the heart rate (Done)
 * Pause/resume: no penalty (Done)

### 5. Training and therapeutic mode 
 * Training: (Done)
 > * Epsilon-greedy with a large epsilon;
 > * Switch also epsilon-greedy.
 * Therapeutic: (Done)
 > * Assigned value function or starts with 0s (pick randomly).
 > * Play the sound with the highest value.
 > * Good: increase it; Bad: decrease it and go to the second highest value

### 6. Logging function, write data to a file. (Done)
 * timestamp, action, soundscape, soundscape index, heart rate, value function, mode

### 7. Fix bug (Done)
 * Loading soundscape using By.id('mute')

 * Have to fix this bug: pause and press next, two sounds will be played at the same time. (done)