
# Sprint 5 Report: Battleship with Money

CS 457  
Tyler Harvey  
https://github.com/BandyElm13/CS-457-Project-BattleShip-With-Money

## Video Walkthrough

[![Sprint 5 video walkthrough](https://img.youtube.com/vi/p2rVnFITAk4/hqdefault.jpg)](https://youtu.be/p2rVnFITAk4)

**Video link:** https://youtu.be/p2rVnFITAk4

# Part A: Impairment & Stateful Reconnection Testing

## A.1 CML Link Condition

To see how the game behaves on a bad network, I applied link conditioning in CML to the link between R1 and the game server, `Cisco Router 1 GigabitEthernet0/3 <-> TH-Server eth0`. Every packet between the clients and the server crosses this link.


| Link | R1 Gi0/3 TH-Server (Subnet C, 192.168.20.0/24) |
| Latency | ~150 ms |
| Jitter | 20 ms |
| Packet loss | 10% |

![CML link condition](Images/sprint5_link_condition.png)

    Link latency was set to 250ms, with 10% packet loss, and a jitteriness of 20ms

The addressing is unchanged from Sprint 4:

| Node | Role | Address |
|------|------|---------|
| TH-Client1 (Player X) | Client, Subnet A via R1 Gi0/1 (192.168.10.1) | 192.168.10.2 (DHCP) |
| TH-Client2 (Player O) | Client, Subnet B via R1 Gi0/2 (192.168.11.1) | 192.168.11.2 (DHCP) |
| TH-Server | Authoritative game server, Subnet C via R1 Gi0/3 (192.168.20.1) | 192.168.20.100 (static) |
| R1 | Default gateway, DHCP for A and B, DNS (`server.harvey.edu` -> 192.168.20.100) | n/a |

![CML topology](Images/BattleShip-Topology.jpg)

## A.2 Wireshark Degradation Analysis

**Capture file:** `sprint_5_degraded_network.pcap`, 224 packets total.
**Captured on:** the impaired R1 Gi0/3 <-> TH-Server link. 
**Game port:** TCP 5000. Server = 192.168.20.100, Client 1 = 192.168.10.2, Client 2 = 192.168.11.2.

<!-- TODO: add the pcap itself to the repo (for example doc/sprint_5_degraded_network.pcap) so the grader can open it. It is not committed yet. -->

### What I was looking for

TCP is reliable, so the game never sees a lost packet. It just gets it late. With 10% loss on the link, Wireshark should show TCP recovering in two ways:

- **Retransmission.** The sender sends a segment, never gets an ACK for it, waits out its retransmission timeout (RTO) and sends the same sequence numbers again. Wireshark flags this as `TCP Retransmission` and the filter is `tcp.analysis.retransmission`. A retransmission can mean the data was lost, or that the data arrived and the ACK was lost. From one side of the link the sender cannot tell the difference. The RTO starts around a second on most stacks and doubles each time it fires, which is why retransmissions are seconds apart in the capture, not milliseconds.
- **Duplicate ACK.** If the receiver gets a segment that is ahead of the one it expects, there is a gap. It re-sends its last cumulative ACK, which says "I still need the byte I asked for before". Wireshark flags the repeats as `TCP Dup ACK` and the filter is `tcp.analysis.duplicate_ack`. A duplicate ACK is a sign of loss or reordering in the *other* direction from the ACK itself.

### Retransmissions (`tcp.analysis.retransmission`): 6 frames

![Wireshark retransmission filter](Images/sprint5_wireshark_retransmission.png)

All 6 retransmitted frames are sent **by the server** (192.168.20.100:5000). That fits the setup, since the server sits directly behind the impaired link and sends most of the game traffic (boards, turn notices, hit/miss, money).

| Frame | Time | Server -> | Flags | Frame length | What it is |
|-------|------|-----------|-------|--------------|------------|
| #30 | 13:49:18.33 | 192.168.10.2:54188 (Client 1) | PSH, ACK | 487 | Resend of a 421-byte payload. In the hex pane I can read the JSON: it is the `BOARD_RESET` message with the `fleet` info (ship types, sizes, symbols) that asks the client to place ships. |
| #32 | 13:49:19.91 | 192.168.11.2:40684 (Client 2) | PSH, ACK | 487 | Same frame length as #30, so most likely the same `BOARD_RESET` going to Client 2. |
| #86 | 13:50:18.74 | 192.168.10.2:54188 (Client 1) | PSH, ACK | 117 | Small game message to Client 1. |
| #123 | 13:51:44.38 | 192.168.10.2:54188 (Client 1) | PSH, ACK | 183 | Game message to Client 1. |
| #146 | 13:52:26.97 | 192.168.11.2:40684 (Client 2) | PSH, ACK | 167 | Game message to Client 2. |
| #211 | 13:53:36.86 | 192.168.11.2:48260 (Client 2) | SYN, ACK | 74 | Retransmitted **SYN-ACK**. See below. |

<!-- TODO: click frames #86, #123 and #146, read the JSON "type" in the bytes pane (for example YOUR_TURN, HIT, MISS, MONEY) and put it in the last column. I only know their sizes, so I did not guess. -->

Notes on the table:

- **#30 and #32 (487 bytes).** The first thing the server sends each client is the 421-byte `BOARD_RESET`, which is the largest message in the protocol. Frame length is 421 bytes of payload plus 66 bytes of Ethernet, IP and TCP headers. These two were sent about 1.6 seconds apart, so they are two different connections each losing a segment, not one connection retrying twice.
- **#86, #123, #146.** These are the smaller turn-by-turn messages. Each one was delayed until the server's RTO fired. In the game that shows up as a pause before the board or turn prompt appears on a client, never as a missing or wrong move.
- **#211 (SYN-ACK).** The source port 48260 is new. Client 2's earlier traffic used port 40684. A new client port means a brand new TCP connection, which is what happens when a client program is started again. TCP's three-way handshake is SYN, SYN-ACK, ACK, and here the server's SYN-ACK went unanswered (lost on the way, or the client's ACK was lost), so the server sent it again. The server only retries the SYN-ACK after its own timeout (about a second on most stacks, and longer each retry), which is why the new connection took extra time to come up. This matches the reconnect part of my demo.
- <!-- TODO: confirm #211 is the relaunch you did in the video (it happens at 13:53:36, right after the dup ACK at 13:53:28 on the old connection). Delete or reword this line if it was something else. -->

### Duplicate ACK (`tcp.analysis.duplicate_ack`): 1 frame

![Wireshark duplicate ACK filter](Images/sprint5_wireshark_dup_ack.png)

| Frame | Time | Direction | Info | Seq | Ack | TCP payload |
|-------|------|-----------|------|-----|-----|-------------|
| #200 | 13:53:28.93 | 192.168.20.100:5000 -> 192.168.11.2:40684 (server -> Client 2) | `[TCP Dup ACK 152#1]` | 2163 | 378 | 0 bytes |

What this means:

- The label `152#1` says this is the **first** duplicate of the ACK the server originally sent in frame #152.
- It carries no data (length 0). The server is only repeating "I have everything from Client 2 up to byte 378 and I am still waiting for the next one".
- It is sent by the **server**, so it is about data going *from Client 2 to the server*. The server received something from Client 2 that was ahead of what it expected, so a client segment was lost or delayed on the way in. The TCP header is 44 bytes (the usual is 32), which means extra options are present. In the TCP options of this frame I can see a SACK option (type 5), which is the server telling Client 2 exactly which later bytes it did get.
- So the impairment hits both directions. The retransmissions above are the server recovering from loss going out, and this dup ACK is the server noticing loss coming in.
- It was only one duplicate. The game sends short messages with long gaps, so there are rarely three duplicate ACKs in a row, and that is the number needed for a fast retransmit. Most recoveries here were done by the RTO timer, which is why the retransmissions are seconds apart.

### RTT and delay

![Wireshark RTT / delta time](Images/sprint5_wireshark_rtt_delta.png)


### How the server holds a dropped player

The server keeps all game state in memory in a `GameSession` object, and each player is a `Player` object holding the name, money, stars, board and connection. When a client's socket goes away (Ctrl+C, crash or lost link), the server's handler for that client runs `on_disconnect()` in `server.py`:

1. It sets that player's connection to `None` and marks the player as not connected. **It does not delete the player.** Board, money and stars stay in memory.
2. If the other player is still connected, it sets the session to **paused**, cancels the turn timer, and broadcasts a `DISCONNECT` message to the opponent saying the game is paused and how long it will wait.
3. It starts a rejoin timer. The length comes from `--rejoin-timeout`. The default in the code is 30 seconds, and for the demo I started the server with:

```bash
python3 -u server.py -p 5000 --rejoin-timeout 60
```

So the grace period was **60 seconds**. During that time `MOVE` messages from the opponent are rejected with an error ("game paused: waiting for opponent to rejoin").

If the timer runs out, `_rejoin_expired()` ends the game and the player still connected wins. If both players are gone, the session ends right away.

### How the client comes back

I relaunch the client with the **same name**:

```bash
python3 -u client.py -i server.harvey.edu -p 5000 -n X
```

**REJOIN calls the state to resume if tehw timmer fully dies then the other client wins by default

### Console logs

**What is in the repo.** The repo's `Logs/` folder only has the Sprint 3 logs (`server_log.txt`, `alice_log.txt`, `bob_log.txt`) from a local run, with the 30 second default. This is the real server line from `Logs/server_log.txt`, showing the disconnect being caught:

```
[17:45:55] socket error from 127.0.0.1:51067: [WinError 10054] An existing connection was forcibly closed by the remote host
[17:45:55] [game 1] bob disconnected; holding data for 30s
[17:45:55] connection 127.0.0.1:51067 closed
```


**My Sprint 5 run (60 s window).**

Server disconnect log:

![Server disconnect log](Images/sprint5_server_disconnect_log.png)

Client reconnect log:

![Client reconnect log](Images/sprint5_client_reconnect_log.png)

<!-- TODO (Tyler): paste your real terminal output here, or delete this block if the two screenshots above are enough. Keep it to what your terminal actually printed.

SERVER:
[22:32:00] [game 1] Tyler disconnected; holding data for 60s

CLIENT 2 (opponent):
```
[INFO] Leaving the game (player quit).

```

CLIENT 1 (relaunched):
```
[INFO] Resolved server.Harvey.edu -> 192.168.20.100
[INFO] Connected to 192.168.20.100:6000
[REJOIN] Reconnected - your saved game state was restored.
```
-->


# Part B: Architectural Choices & Retrospective

## B.1 Threads vs. Selectors: what I actually built

The server is **multithreaded** using the `threading` module, not `selectors`. The model is:

- **One accept loop** in the main thread (`server.py`, `main()`). One accpet loop so it would beed to happen every time a clinet disconnected
- **One `GameSession per 2 players so the server didnd need to focus on more then one
- **One `threading.Lock` per session** guards all game state (boards, turn, money, stars, paused flag). Every `JOIN`, `PICK`, `MOVE` and disconnect is handled while holding it, Thi sis so a clinet canb only m,ove when its there turn to


### Trade-offs

| **Overhead** | One OS thread (and its stack) per client. Fine for a two-player game and a few sessions. | One thread total, very small per-client cost. |
| **Context switching** | The OS switches between threads, and Python's GIL means only one thread runs Python at a time. For a turn-based game that mostly waits on sockets, this does not matter. | No thread switching, but one slow handler blocks everyone. |
| **Locks and queues** | I need real locks (RLock, Lock, send lock) and I have to keep the lock order straight. A mistake means a race or a deadlock. | Little or no locking, since one thread touches all state. |
| **State isolation** | Easy to reason about per client: each thread has a simple blocking loop, and each `GameSession` is its own object. | Per-connection state has to be tracked by hand in a table, and half-read frames have to be tracked per socket. |
| **Scalability** | Gets heavy with hundreds or thousands of connections (thread count, memory). | Scales much better to many idle connections. |
| **Timers** | `threading.Timer` is easy to use but adds more threads that must lock correctly. | Timers live in the same loop, so they are simpler to coordinate. |



## B.2 Standard Library Modules Used

E

| Module | Used in | Why I used it |
|--------|---------|---------------|
| `socket` | `server.py`, `client.py`, `protocal.py` | TCP stream sockets: `bind`, `listen`, `accept`, `connect`, `gethostbyname` for the DNS lookup of `server.harvey.edu`. |
| `threading` | `server.py`, `protocal.py` | A thread per client, the `RLock` and `Lock` objects, and the `Timer`s for turn and rejoin timeouts. |
| `json` | `protocal.py` | Serialize every message as structured JSON, as the protocol blueprint says. |
| `struct` | `protocal.py` | Pack and unpack the 4-byte big-endian length header that frames each message on the TCP stream. |
| `argparse` | `server.py`, `client.py` | Command line flags: `-p`, `--host`, `--rounds`, `--turn-timeout`, `--rejoin-timeout` on the server; `-i`, `-p`, `-n`, `--auto` on the client. It also validates the port range. |
| `random` | `server.py`, `client.py`, `Board.py` | Pick who goes first, random ship placement, and the `--auto` test bot. |
| `signal` | `server.py` | Turn SIGTERM into a clean shutdown, like Ctrl+C. |
| `time` | `server.py` | Timestamps on server log lines. |
| `sys` | `server.py`, `client.py` | Exit codes and checking whether stdin is a terminal. |
| `abc` | `Ships.py` | An abstract base class so each ship type has to define its size, health and symbol. |

## B.3 What Went Right

The Game handles states reconnects sendion g and reciving very well. the 4 bytes endian for transmitting the json worth of info was simple and didnd need to be that advanced
## B.4 What Could Be Improved

The code could be refactoed and be explained better

- **The client has no auto-reconnect loop.** If the connection drops, the client prints that the connection was lost and exits. I have to start it again by hand with the same name, and I have to do it inside the rejoin window. A retry loop that reconnects and reuses the `REJOIN` handling would fix this.
- **Identity is the player name only.** Whoever types the same name during the grace period gets that seat. There is no token or password. A short random token handed out at `JOIN` and checked on rejoin would stop someone taking over a seat.
- **State is only in memory.** If the server stops or restarts, every game, board and money total is gone. After `GAME_OVER` it is purged on purpose, so there are no permanent wallets. Saving to a file or a database would be needed for that.
- **Column/row input is easy to mix up.** Targets are `x y`, which is column then row, zero-based. When I tested, a shot that "should have been a hit" was a miss when I typed the numbers in row, column order. The game logic is correct. The prompt wording is the problem, and it could say "column row" and label the axes more clearly.
- **The default rejoin window is only 30 seconds.** That is tight when a relaunch plus a lossy connection can take several seconds. I used `--rejoin-timeout 60` for the demo, but the default should probably be longer.
- **Smaller things.** A disconnect in the lobby is not held (the player is just removed). If both players disconnect, the game ends immediately. Choosing to quit mid-game still starts the hold instead of an instant forfeit. After a hit the same player shoots again, which surprised me at first (it is intended, but the client could say so).
- **Connect timeout.** The client gives up after 10 seconds when connecting. With 10% loss and a lost SYN, that can fail, and I just run the command again.

---