# Tic-Tac-Toe

Play tic-tac-toe with a friend in your browser. Create a room, share the room code, and chat between turns. Each move is recorded on Ethereum's Sepolia test network.

Every game has its own smart contract that maintains the board, enforces the rules, and determines the winner.

**[Play online](https://tictactoe-smartcontract.netlify.app/)**

![Tic-tac-toe multiplayer game showing the board, connected players, and game chat](docs/images/tic-tac-toe.png)

## How to play

Both players need a browser wallet such as [MetaMask](https://metamask.io/), a separate wallet address, and some Sepolia test ETH to cover transaction fees.

You can obtain test ETH from one of the [Sepolia faucets listed on ethereum.org](https://ethereum.org/en/developers/docs/networks/#sepolia).

### Start a game

1. Switch your wallet to the **Sepolia** test network.
2. [Open the game](https://tictactoe-smartcontract.netlify.app/) and connect your wallet.
3. Click **Create Room** and share the six-character room ID with your friend.
4. Have your friend enter the room ID and click **Join Room**.
5. Once both players have joined, the host clicks **Start Game** and approves the transaction to deploy the game contract.

The host plays X and moves first.

### Take a turn

Select an empty square and click **Submit Move**. Approve the transaction in your wallet. The board updates for both players once the network confirms your move.

Get three marks in a row, column, or diagonal to win. If the board fills up without a winner, the game ends in a draw.

You can chat with your opponent while waiting for transactions to confirm.

### Play again

After a win, the losing player can click **Restart Game** to begin another round. After a draw, player O can restart.

The player who restarts moves first.

Keep the game open until you finish. If either player disconnects, the room returns to the lobby and the current match cannot be resumed through the interface.

## Architecture and design decisions

The application combines a React frontend, a Node.js multiplayer server, and Solidity smart contracts. Each component handles a different part of the game.

### Multiplayer and communication

The [Socket.IO server](https://github.com/usr1l/tic-tac-toe-js/blob/main/tictactoe-server/server.js) manages rooms, player connections, chat messages, and game updates.

Keeping these interactions off-chain allows players to join rooms and exchange messages immediately, without submitting blockchain transactions.

### Game state and validation

When the host starts a game, the [factory contract](https://github.com/usr1l/tic-tac-toe-js/blob/main/contracts/TicTacToeFactory.sol) deploys a new instance of the [TicTacToe contract](https://github.com/usr1l/tic-tac-toe-js/blob/main/contracts/TicTacToe.sol).

Each instance maintains its own board, player addresses, turn order, and result. The contract checks every move against the rules before updating the board.

Players can reuse the same contract for subsequent rounds, avoiding the cost of deploying a new contract for every rematch.

### What happens when you make a move?

Consider the board in the screenshot above. X can win by playing the bottom-middle square.

1. The React client calls `makeMove(2, 1)` through ethers.js.
2. The contract checks that the game is active, it is X's turn, and the square is empty.
3. The contract places X on the board, detects the completed bottom row, and records the winner.
4. Once the transaction confirms, the client reads the updated board and result from the contract.
5. The Socket.IO server relays the update to both players.

The contract determines which moves are valid. The multiplayer server relies on the submitting client to report the confirmed board state.

This design allows players to chat and receive status updates while a transaction is pending. The tradeoff is that every move requires wallet approval, a transaction fee, and network confirmation.

### Technology stack

| Component | Technology |
|---|---|
| Frontend | React, Vite, JavaScript |
| Multiplayer server | Node.js, Express, Socket.IO |
| Smart contracts | Solidity |
| Blockchain integration | ethers.js |
| Development and testing | Hardhat, Mocha, Chai |
| Network | Ethereum Sepolia |
| Hosting | Netlify, Fly.io |

## Local development

### Prerequisites

- Node.js 22.12 or later in the 22.x series
- npm
- A browser wallet with access to Sepolia

### Installation

Clone the repository and install the frontend and server dependencies.

```bash
git clone https://github.com/usr1l/tic-tac-toe-js.git
cd tic-tac-toe-js

npm ci --prefix tictactoe-server
npm ci --prefix tictactoe-frontend
```

### Start the multiplayer server

```bash
npm start --prefix tictactoe-server
```

The server listens on port `5001` by default.

### Start the frontend

In a second terminal, from the repository root, run:

```bash
npm run dev --prefix tictactoe-frontend
```

Open [localhost:5173](http://localhost:5173) in your browser.

The frontend and multiplayer server now run locally. The application still connects to the deployed Sepolia factory contract.

To test both sides of a match on one computer, use two browser profiles with different wallet addresses.

## Testing

The [smart contract test suite](https://github.com/usr1l/tic-tac-toe-js/blob/main/test/TicTacToe.cjs) covers:

- Player assignment and board initialization
- Preventing players from playing against themselves
- Move validation and turn progression
- Occupied squares
- Win detection
- Full-board game completion
- Restarting a game and resetting the board

Install the contract dependencies from the repository root.

```bash
npm ci
```

Run the tests against Hardhat's local network.

```bash
PRIVATE_KEY="$(openssl rand -hex 32)" npx hardhat test --network hardhat
```

The current Hardhat configuration requires a private key during initialization, even when running locally. This command generates a temporary key for the test process using OpenSSL and a POSIX-compatible shell.

The tests require no Sepolia ETH or funded wallet.

Expected result:

```text
8 passing
```

## License

The [Solidity contracts](https://github.com/usr1l/tic-tac-toe-js/tree/main/contracts) declare the MIT license. The [multiplayer server](https://github.com/usr1l/tic-tac-toe-js/blob/main/tictactoe-server/package.json) declares the ISC license.
