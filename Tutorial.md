## Deployment Tutorial (Anchor)

This guide explains how to build and deploy the program using the Anchor framework.

 Prerequisites
- Solana CLI
- Rust
- Anchor
- Node.js (18+)

 1. Install Solana
bash
sh -c "$(curl -sSfL https://release.solana.com/stable/install)"


 2. Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

3. Install Anchor
cargo install --git https://github.com/coral-xyz/anchor avm --locked
avm install latest
avm use latest

4. Clone the repository
git clone https://github.com/0xDragibus/GazBallProtocol.git
cd GazBallProtocol

5. Select devnet
solana config set --url https://api.devnet.solana.com

6. Create or load a wallet
solana-keygen new

7. Fund wallet (devnet faucet)
solana airdrop 2

8. Set the Program ID

Generate a program keypair and copy the address:

solana-keygen new --outfile target/deploy/pump_fee_buyback-keypair.json
solana address -k target/deploy/pump_fee_buyback-keypair.json


Paste the program ID in:

programs/pump_fee_buyback/src/lib.rs → declare_id!

Anchor.toml → [programs.devnet]

9. Build the program
anchor build

10. Deploy to devnet
anchor deploy --provider.cluster devnet

11. Verify deployment
solana program show <PROGRAM_ID>
