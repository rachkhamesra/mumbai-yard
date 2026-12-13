# Last Local — A Mumbai Chase

A hidden-movement chase game played on a map of Mumbai. Five detectives hunt a fugitive called Bhoot, who travels unseen by taxi, BEST bus, local train and ferry and only surfaces on set rounds.

**Play:** https://rachkhamesra.github.io/mumbai-yard/

## Ways to play

- **Hunt solo:** run all five detectives against the computer's Bhoot.
- **Play as Bhoot:** escape five computer detectives.
- **Pass and play:** 2 to 6 people on one screen; one plays Bhoot, the rest share the detectives.
- **Online, up to 6 players:** one player presses *Host a game* and sends the invite link. Friends open it on their own computers or phones, type a name and press *Join*. One player can take the Bhoot seat; everyone else takes as many detectives as they like. The computer plays any empty seat, Bhoot included.

## Atal Setu

A taxi-only crossing connects Sewri and Chirle, with ordinary taxi routes from Chirle to JNPT and Belapur. Detectives pay **4 taxi tickets** per crossing, including during rush hour. The free-ride power does not waive the toll. Bhoot retains unlimited taxi travel and can also use a hidden ticket.

## Game options

Mumbai events (floods, mega blocks, strikes, festival crowds), rush hour, detective powers, Easy/Normal/Hard computer players, and Quick (15 rounds) or Standard (22 rounds) games. Every game ends with an animated replay of everyone's moves.

## How online play works

The whole game is one static `index.html`. Online games pass small messages through a free public MQTT server ([EMQX](https://www.emqx.com/en/mqtt/public-mqtt5-broker), with [HiveMQ](https://www.hivemq.com/mqtt/public-mqtt-broker/) as a fallback) over a secure web socket, so they work on almost any network. The host's browser runs the game, so the host should keep the page open until the game ends. Messages on a public server can be read by anyone who guesses the room code, so don't put anything private in your player name.
