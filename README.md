<p align="center"><img src="assets/banner.svg" alt="call stack" width="100%"></p>

<p align="center"><b><a href="https://salmaalsaghir.github.io/call-stack/">▶ play it in your browser</a></b></p>

## ✦ what is this

a puzzle game where the EVM's rules are how you move. the vault owes you 10. your job is to leave with all 30, by calling back in before it writes anything down (¬‿¬)

<p align="center"><img src="assets/room1.png" alt="room 1 with three copies of the player on the stack" width="320"></p>

## ♡ how to play

| do this | what happens | the real thing |
|---|---|---|
| step on the purple pad | you get 10 | `withdraw()` sends ETH first |
| enter the pink door | a new copy starts, the old one waits | reentrancy |
| reach the green ledger | that copy returns, balance becomes 0 | state update, too late |
| fail any check | the whole room rewinds | revert |
| run out of steps | also rewinds | out of gas |

controls: arrow keys, WASD, on-screen buttons or swipe.

## ☠︎ the bug behind it

```solidity
(bool ok, ) = msg.sender.call{value: amount}(""); // money leaves first
require(ok);
balance[msg.sender] = 0;                          // ledger updates after
```

the fix is checks, effects, then interactions: set the balance to 0 **before** sending.

this is a simplified model for learning, not an EVM simulator.

## run it locally

it is one file. open `index.html`.

## roadmap

- [x] room 1: reentrancy
- [x] room 2: flash loan and price manipulation
- [ ] room 3: auditor mode, defend the same rooms

---

made by [Salma Alsaghir](https://salmaalsaghir.github.io/), with help from Claude ✦
