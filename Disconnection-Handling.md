1. Client disconnects and updates its UI to a waiting state and starts advertising
2. Peers take note that this client has disconnected
3. A designated peer (DP) starts browsing for any disconnected peers in the background
4. When the DP finds a disconnected peer, invite it in the background
5. Disconnected peer accepts and connects
6a. Disconnected peer requests a game state from a random peer
6b. If no response comes back, try again with a new peer after a timeout
7. Process the game state and enter the game