# AAS Project
## Personal Sound Library
The contents of personal sound library are based in part on the patient's sound preferences.

* Group sounds by music features, or
* Group sounds by keywords

> Example: 
> * Given some keywords (Japanese garden, white noise, ...), ask the subject to select some keywords.
> * Find out the most related 10 sounds.

## Volume Calibration
The volume setting of sounds should be calibrated before the experiment.

> Example:
> * Play bird sound.
> * Ask the subject to tune the volume using a slide bar.

## Two Modes 
The system has two modes: "discovery" and "therapeutic". The learning agent operates on a five-minute "time step".
> * Discovery: Learn which sounds elicit relaxation from the patient.
> * Therapeutic: Sounds that have been useful to the patient in the past are favored.

### "Discovery" Mode 
* When the patient feels well.
* The agent explores the patient's personal sound library in a time-varying environment (e.g. greedy).
* The learning agent builds up ‘true’ values for the sounds.
* All sounds are initialized with high values, and played randomly.

### "Therapeutic" Mode
* When the patient is anxious.
* The agent ‘sticks’ with an action when it receives a reward indicating that a relaxation response has been elicited by the patient, <br /> and it associates the action it took with that response. `action with an action value greater than a threshold.`
* Switching sound: choose the action with the (second) highest action value, when the reward indicates that the patient is no longer relaxed.

### Switching Modes
* Patient starts feeling anxious. (Discovery -> Therapeutic)
* Patient feels well, and intends to hear more sounds. (Therapeutic -> Discovery) <br /> e.g. pre-surgery protocol

### Manual Overrides
* Stop or mute.
* Switch sound immediately from the patient’s reaction.

## Play Sounds and Observe Reward
* A small library (perhaps 10 soundscapes) of high-fidelity soundscapes for each patient.
* Fade-in and fade-out effects.
* Measure heart rate variability (HRV) using phone camera (HRV Camera APP).
* The agent deals with the data (csv file) from the APP.

## System Design
[User Stories](https://github.com/YouruiGuo/AAS/wiki/User-Stories)

![](https://github.com/YouruiGuo/AAS/blob/main/img/aas.png)