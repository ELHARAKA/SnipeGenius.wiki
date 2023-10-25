**config.py**: Sets up logging, displays startup banner, and initializes connections to Binance Smart Chain.

**coinOps.py**: Retrieves specified token and WBNB balances for a given address.

**wallet.py**: Handles encryption, storage, and retrieval of wallet and Google credentials.

**snipegenius.py**: Conducts safety checks on tokens by verifying ownership, checking against a blacklist, analyzing token parameters, performing simulated transactions, and searching for associated risks online.

**transactions**: Manages and executes buy transactions on new token pairs.

**snipe.py**: Initiates SnipeGenius.

**ABIs (wbnb, router, factory, pair)**: These ABIs enable SnipeGenius to interact with PancakeSwap's Factory, Router, WBNB, and Pair contracts.

**blacklist.txt**: Tokens owned by blacklisted addresses are skipped during transactions.

**trade_history.log**: SnipeGenius' trade log, recording trade-related data, events and errors for debugging.