# Encrypted NFC Fare Terminal

**A small working version of the tap-to-pay system on the New York City subway, built from scratch by Abek Khokhar.**

![A screen reading "Tap Card" next to a model subway train, a card reader, and three white cards](images/demo-setup.jpeg)

### ▶ [Watch the demo video](https://youtu.be/GjvgxuKSTqs)

## What is it?

When you tap a card to ride the subway, a machine checks the card, takes the fare, and lets you through. I wanted to know how that works, so I built my own.

You tap a card on the white reader. The screen tells you if you can ride, and the model train's headlights flash green for yes or red for no.

It uses pretend money. It is not connected to the MTA or to any bank.

## How a ride works

1. **Tap your card.** The terminal checks that the card is real.
2. **Pay the fare.** It takes $3.00 off the balance stored on the card.
3. **Get a free transfer.** Tap again within two minutes and the second ride is free.
4. **Run out of money.** If the card has less than $3.00, the ride is denied.

## How to add money

1. Pick an amount on the screen.
2. Enter a PIN and tap the bank card. You need both, like at an ATM.
3. Tap the fare card, and the money is added.

## What makes it secure?

**Copied cards don't work.** Every card has an ID number that anyone nearby can read and copy. Trusting that number would be like letting someone in because they know your name. My cards also hold a secret key, and the terminal makes each card prove it has that key, without ever saying the key out loud. A copy with only the ID number gets turned away.

**The records can't be quietly changed.** Every tap is written to a log, and each entry is linked to the one before it. If someone edits an old entry, the chain breaks and a check shows exactly where.

## What is it made of?

![The model subway train on its stand, with the white card reader in front](images/train-and-reader.jpeg)

- **A tiny computer** (Raspberry Pi) that runs everything
- **A card reader** inside the white box you tap
- **Three smart cards:** two for riding and one that acts as the bank card
- **A model subway train** with headlights I wired in myself
- **Two cases** I designed and 3D printed

It starts by itself when plugged in, and it works without internet.

## Want to know more?

- **[Build log](BUILD-LOG.md):** the full story, including what went wrong
- **[Technical details](TECHNICAL.md):** how it works, for engineers
- **[Code](code/):** the software. My real keys and PIN are not included.

---

Built by Abek Khokhar in New York City, June to July 2026.
