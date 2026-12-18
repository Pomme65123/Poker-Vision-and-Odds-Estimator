# Poker Vision and Odds Estimator

A Texas Hold'em project that uses computer vision to recognize playing cards in a poker-table image and estimates a player's chance of winning with those cards.

## Idea

The project combines two related tasks:

1. **Card recognition:** identify the player's two hole cards and the community cards on the table from an image.
2. **Equity estimation:** estimate the probability that the player's hand wins or ties against a specified number of opponents, given the recognized cards.

The machine-learning component handles card recognition. A separate poker-hand evaluator and simulation handle the odds calculation. Keeping these parts separate makes it possible to measure the vision model and the odds estimator independently.

## Dataset

The initial candidate dataset is [Playing Cards — Roboflow Universe, version 4](https://universe.roboflow.com/augmented-startups/playing-cards-ow27d/dataset/4).
