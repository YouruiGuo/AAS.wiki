### 1. Add a master volume slider

### 2. Add a filter to webcam heart rate monitor, smoothing function.

### 3. Plot the data for comparing webcam and pulse sensor, correlation.

### 4. Switch button, auto-next, pause/resume.
 * Switch button: Maximum penalty
 * Auto-next: Depends on the heart rate
 * Pause/resume: no penalty

### 5. Training and therapeutic mode 
 * Training: (Done)
 > * Epsilon-greedy with a large epsilon;
 > * Switch also epsilon-greedy.
 * Therapeutic:
 > * Assigned value function or starts with 0s (pick randomly).
 > * Play the sound with the highest value.
 > * Good: increase it; Bad: decrease it and go to the second highest value

### 6. Logging function, write data to a file. (Done)
 * timestamp, action, soundscape, heart rate, value function