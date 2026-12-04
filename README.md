# Color Bottles (Guess the Order)

A Unity and C# logic puzzle published as **Guess the Order**. Swap coloured bottles on a shelf to discover the hidden order using the number of correct positions as a clue.

[Play Guess the Order in your browser](https://play.unity.com/en/games/742d21e0-d0a6-445a-b91e-4c492e81f47f/guess-the-order)

## How to play

Click one bottle to select it, then click another to swap the pair. The feedback tells you how many bottles occupy a correct position. Use that count to plan your next move. Match every position to solve the puzzle. The interface tracks elapsed time and the number of swaps.

## What I implemented

- [GameManager](Assets/Scripts/GameManager.cs) randomises bottle placement, stores the hidden sequence and checks matches position by position after each swap.
- [Bottle](Assets/Scripts/Bottle.cs) handles click selection. The game uses DOTween for movement feedback and [SoundManager](Assets/Scripts/SoundManager.cs) for selection and swap sounds.
- [UIManager](Assets/Scripts/UIManager.cs) updates the match count, swaps and elapsed time.

## Learning context

I built this prototype while studying Unity Learn’s Junior Programmer pathway. I started from an empty URP template and implemented the sequence, selection, swapping and feedback systems in C#.

## Open in Unity

Add the cloned repository root to Unity Hub using **Unity 6000.4.6f1**. Let Unity restore the [packages](Packages/manifest.json), including URP 17.4.0 and Input System 1.19.0. [DOTween](Assets/Plugins/Demigiant/DOTween/readme.txt) is already included. Open the [Menu scene](Assets/Scenes/Menu.unity) and enter Play Mode. Use a mouse for the desktop or browser build.

## Media

[Watch the gameplay clip](https://www.youtube.com/watch?v=zJWEgvL1z9c) · [View a gameplay screenshot](https://github.com/ronaldoLS/rs-studio/blob/main/public/images/unity-vr/guess_the_order/img1_guess_the_order.jpg).
