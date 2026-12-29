# Dama'a

Dama'a listens to water sounds and recognises a leak. 

## Prototype and product

| | Prototype today | Real product |
| --- | --- | --- |
| Sensor | Laptop microphone | Vibration sensor clipped onto the pipe |
| Training data | Computer-made sounds for the demo, or clips recorded on the Train page | New vibration recordings from real pipes |
| Status | Working | Planned, not yet built or tested |

We use sound today because every laptop has a microphone. The method should carry over to vibration, but the model must be trained again on vibration data.

## Run it

Open https://omar-mo-elb.github.io/damaa/ in Chrome or Edge on a laptop. There is nothing to install.

## Teach it (Omar)

1. Open **Train**. Choose a sound, choose Training, and press **Record 10 seconds**. Do this three times per sound.
2. Switch to **Test** and record 10 seconds per sound, in a different washroom if you can.
3. Record only in an empty washroom, with permission. Play the clips and delete any with a voice in them.
4. Press **Train the model**, then read **Results**. Write down the score and any mistake.
5. Press **Save project file**. Then upload `damaa-data.js` at https://github.com/omar-mo-elb/damaa/upload/main and press **Commit changes**. The live page updates in a minute or two.

If the demo will play sounds from a phone, train it on sounds played from that phone too. A speaker changes the sound.

**Load practice sounds** makes computer-generated sounds so you can rehearse the screens. Never report a score from them.

**The demo on the Monitor page** plays computer-made leak, tap and flush sounds. When the page opens, a small model trains in the browser on other computer-made sounds, then recognises these live. No score is shown for it, because it says nothing about real water.

## Change it

This repository is the only copy we edit. Commit after each real change: new recordings, a new model, a fix. The live page updates by itself.

## Explain it

- **Why sound and not vibration?** We had no vibration sensor today. Moving water makes both, so sound lets us test the idea first.
- **What does the model see?** One second of sound, turned into 97 numbers: the strength, variation and speed of change of 32 pitch bands, plus the overall loudness.
- **What is the model?** A small neural network with one hidden layer of 24 units and four outputs: silence, tap, flush and leak.
- **How is it trained?** It makes 240 passes over the training clips. After each pass it adjusts its weights to reduce its mistakes.
- **Why keep test clips aside?** A model can memorise. Only sounds it has never heard show whether it learned.
- **Why wait 10 seconds?** Short sounds should not raise an alert. A real product would wait much longer.
- **How are litres worked out?** Leak rate x time. The rate of 0.5 litres a minute is our assumption. We do not measure flow.

## Who made what

Claude wrote the first version of this code and the wording of the repair request. The team recorded the sounds, trained and tested the model, and made the changes shown in the commit history. For the second model, Claude chose and cut the dataset clips, trained the model and fixed bugs at the team's direction, and the team supplied three phone recordings (two flushes and one tap). Update this line so that it stays true.

## Second model, trained on real recordings

The published `damaa-data.js` holds a second model, separate from the computer-made demo above. The microphone, the "Play test" buttons and the Results page use it. It names 57 of its 60 test clips correctly, including 15 of 15 leak clips. That covers these recordings only. It has not been tested on a live microphone.

Most clips come from [Water Leakage Voice Data](https://huggingface.co/datasets/aemreozturk/water_leakage_voice_data), used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite: Öztürk, A.E., Kıymık, E. & Özkök, K.M. *Novel dataset and model for restroom sound event classification.* Sci Rep 15, 32212 (2025). https://doi.org/10.1038/s41598-025-18154-z

- **Leak** is one tap at 0.5 litres a minute, standing in for a leak. **Tap** is one tap at 4.3 litres a minute. **Silence** is the quiet part after a flush.
- We cut one-second clips. Training clips also had their volume and tone changed, and some have our own background sound mixed in. Dataset test clips are unchanged and come from separate recordings.
- One of our flush recordings is used for training and the other for testing. Our one tap recording is split between the two, so those test clips are easier.

## Limits

It has not been tested with a vibration sensor or on real leaks. Rooms marked "Sample data" are examples.
