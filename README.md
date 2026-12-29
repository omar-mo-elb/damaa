# Dama'a

Dama'a listens to water sounds and recognises a leak. 

## Prototype and product

| | Prototype today | Real product |
| --- | --- | --- |
| Sensor | Laptop microphone | Vibration sensor clipped onto the pipe |
| Training data | Water sounds we recorded | New vibration recordings from real pipes |
| Status | Working | Planned, not yet built or tested |

We use sound today because every laptop has a microphone. The method should carry over to vibration, but the model must be trained again on vibration data.

## Run it

Open `index.html` in Chrome or Edge on a laptop. There is nothing to install.

## Teach it (Omar)

1. Open **Train**. Choose a sound, choose Training, and press **Record 10 seconds**. Do this three times per sound.
2. Switch to **Test** and record 10 seconds per sound, in a different washroom if you can.
3. Record only in an empty washroom, with permission. Play the clips and delete any with a voice in them.
4. Press **Train the model**, then read **Results**. Write down the score and any mistake.
5. Press **Save project file** and put `damaa-data.js` in this folder, next to `index.html`.

If the demo will play sounds from a phone, train it on sounds played from that phone too. A speaker changes the sound.

**Load practice sounds** makes computer-generated sounds so you can rehearse the screens. Never report a score from them.

## Put it online (Ashley)

1. Create a public GitHub repository and upload everything in this folder. This is your first commit.
2. In the repository, open Settings, then Pages. Deploy from the `main` branch.
3. Open the link in a private window and check that it works without a login.
4. Commit again after each real change: new recordings, a new model, a fix. That is your version history.

## Explain it

- **Why sound and not vibration?** We had no vibration sensor today. Moving water makes both, so sound lets us test the idea first.
- **What does the model see?** One second of sound, turned into 97 numbers: the strength, variation and speed of change of 32 pitch bands, plus the overall loudness.
- **What is the model?** A small neural network with one hidden layer of 24 units and four outputs: silence, tap, flush and leak.
- **How is it trained?** It makes 240 passes over the training clips. After each pass it adjusts its weights to reduce its mistakes.
- **Why keep test clips aside?** A model can memorise. Only sounds it has never heard show whether it learned.
- **Why wait 10 seconds?** Short sounds should not raise an alert. A real product would wait much longer.
- **How are litres worked out?** Leak rate x time. The rate of 0.5 litres a minute is our assumption. We do not measure flow.

## Who made what

Claude wrote the first version of this code and the wording of the repair request. The team recorded the sounds, trained and tested the model, and made the changes shown in the commit history. Update this line so that it stays true.

## Limits

It has not been tested with a vibration sensor or on real leaks. Rooms marked "Sample data" are examples.
