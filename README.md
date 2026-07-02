# base123ui
0x9e4E1f2B064a489E48EB9b427fD0f742bdEb9e4C
import time
from collections import defaultdict
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 20

MIN_PROJECTS = 5
EARLY_ACTIVITY_LIMIT = 15

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


class WalletScore:

    def __init__(self):

        self.projects = set()
        self.early_entries = 0
        self.received = 0
        self.sent = 0

    @property
    def score(self):

        value = 0

        value += len(self.projects) * 2
        value += self.early_entries * 5
        value += min(self.received, 20)
        value += min(self.sent, 20)

        return value


def main():

    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Building wallet reputation scores...\n")

    last_block = w3.eth.block_number

    token_activity = defaultdict(int)

    wallets = defaultdict(WalletScore)

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                logs = w3.eth.get_logs({

                    "fromBlock": current_block - WINDOW_BLOCKS,
                    "toBlock": current_block,
                    "topics": [TRANSFER_TOPIC]

                })

                current_activity = defaultdict(int)

                for log in logs:

                    token = log["address"]

                    sender = decode_address(log["topics"][1])
                    receiver = decode_address(log["topics"][2])

                    current_activity[token] += 1

                    if sender != ZERO:

                        wallets[sender].projects.add(token)
                        wallets[sender].sent += 1

                    if receiver != ZERO:

                        wallets[receiver].projects.add(token)
                        wallets[receiver].received += 1

                        if token_activity[token] <= EARLY_ACTIVITY_LIMIT:

                            wallets[receiver].early_entries += 1

                for token, value in current_activity.items():

                    token_activity[token] = value

                print(
                    f"\nBlocks "
                    f"{current_block-WINDOW_BLOCKS}"
                    f" -> {current_block}"
                )

                ranking = sorted(

                    wallets.items(),

                    key=lambda x: x[1].score,

                    reverse=True

                )

                for wallet, profile in ranking[:20]:

                    if len(profile.projects) < MIN_PROJECTS:
                        continue

                    print("⭐ Wallet Reputation")
                    print("Wallet:", wallet)
                    print("Score:", profile.score)
                    print("Projects:", len(profile.projects))
                    print("Early Entries:", profile.early_entries)
                    print("Transfers In:", profile.received)
                    print("Transfers Out:", profile.sent)
                    print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:

            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
