# Shaastra CTF 2027 — Maze Puzzle

**Category:** Maze / Graph Exploration  
**Team:** PULSE PROTOCOL  
**Participant:** Sangeeth Marisamy  
**Competition:** Shaastra CTF 2027  
**Connection:** `nc 34.100.195.217 5002`

## 1. Challenge Overview

The challenge presented a dark labyrinth accessible through a live terminal connection. The player had to navigate using `w`, `s`, `a`, and `d` without a map or local binary.

The server provided feedback after every movement, including the number of exits available from the current cell.

## 2. Initial Reconnaissance

The initial connection displayed:

```text
You wake up inside a dark labyrinth. Navigate using w/s/a/d.
Start. (exits: 1)
Move>
```

Testing different directions revealed three important responses:

- `Blocked by a wall.` — the direction was blocked.
- `Moved. (exits: N)` — movement succeeded, and the new cell had N exits.
- `You're trapped!` — the move led to a fatal trap and terminated the connection.

This suggested that the maze could be represented as a graph:

1. Each reachable cell represented a vertex.
2. Each safe movement represented an edge.
3. The reported exit count represented the degree of the current vertex.
4. Some directions led to fatal traps rather than ordinary walls.

## 3. Key Observation — The Maze Was Static

The most important discovery was that the maze behaved deterministically across separate connections.

Replaying the same sequence, `ddssa`, consistently produced the same exit counts:

```text
d -> Moved. (exits: 2)
d -> Moved. (exits: 2)
s -> Moved. (exits: 2)
s -> Moved. (exits: 3)
a -> Moved. (exits: 2)
```

This allowed exploration progress to be retained between connections.

Instead of restarting the investigation after every trap, I could record discovered cells, safe paths, blocked directions, and fatal directions, then reconnect and continue from the starting cell.

## 4. Graph-Based Exploration Strategy

I represented the maze using four data structures:

| Structure | Purpose |
|---|---|
| `cells` | Stores discovered coordinates and their exit counts |
| `safe` | Stores known-safe movement edges |
| `walls` | Stores directions blocked by walls |
| `fatal` | Stores directions that trigger traps |

The explorer followed this process:

1. Run BFS over known-safe edges to find the nearest cell with an unexplored direction.
2. Navigate to that cell using previously discovered safe paths.
3. Try one unexplored direction.
4. Classify the server response:
   - `Blocked by a wall` → record the wall.
   - `Moved` → record the new cell and safe edge.
   - `You're trapped!` → record the fatal direction, reconnect, and restart from the origin.
   - Flag output → stop exploration.

This avoided blindly testing random movement sequences.

## 5. Explorer Script

The following Python script implements the graph exploration logic:

```python
import socket, re
from collections import deque

HOST, PORT = "34.100.195.217", 5002

DELTA = {
    'w': (0, 1),
    's': (0, -1),
    'a': (-1, 0),
    'd': (1, 0)
}

OPP = {'w': 's', 's': 'w', 'a': 'd', 'd': 'a'}
DIRS = 'wasd'


class Conn:
    def __init__(self):
        self.s = socket.create_connection((HOST, PORT), timeout=10)
        self.s.settimeout(3)
        self.buf = b""

    def recv_until(self, marker=b"Move>"):
        while marker not in self.buf:
            try:
                chunk = self.s.recv(4096)
            except socket.timeout:
                break

            if not chunk:
                break

            self.buf += chunk

        data, self.buf = self.buf, b""
        return data.decode(errors="replace")

    def send(self, m):
        self.s.sendall(m.encode())
        return self.recv_until()

    def close(self):
        try:
            self.s.close()
        except:
            pass


def parse(resp):
    if "Shaastra{" in resp:
        return "flag", resp

    if "Blocked by a wall" in resp:
        return "blocked", resp

    if "Moved." in resp:
        m = re.search(r"exits:\s*(\d+)", resp)
        return "moved", int(m.group(1)) if m else None

    if "trapped" in resp.lower():
        return "dead", resp

    return "other", resp


class Model:
    def __init__(self):
        self.cells = {(0, 0): 1}
        self.safe = {}
        self.walls = set()
        self.fatal = set()

    def add_safe(self, cell, d, nc):
        self.safe[(cell, d)] = nc
        self.safe[(nc, OPP[d])] = cell

    def adj(self, cell):
        return {
            d: self.safe[(cell, d)]
            for d in DIRS
            if (cell, d) in self.safe
        }

    def untried(self, cell):
        return [
            d for d in DIRS
            if (cell, d) not in self.safe
            and (cell, d) not in self.walls
            and (cell, d) not in self.fatal
        ]


def bfs_to_frontier(model, start):
    q = deque([start])
    prev = {start: None}

    while q:
        c = q.popleft()

        if model.untried(c):
            path = []
            cur = c

            while prev[cur] is not None:
                pc, pd = prev[cur]
                path.append((pd, cur))
                cur = pc

            return c, list(reversed(path))

        for d, nc in model.adj(c).items():
            if nc not in prev:
                prev[nc] = (c, d)
                q.append(nc)

    return None, None


def main():
    model = Model()
    conn = Conn()
    conn.recv_until()
    current = (0, 0)

    while True:
        target, path = bfs_to_frontier(model, current)

        if target is None:
            print("No frontiers left")
            return

        for d, nc in path:
            typ, _ = parse(conn.send(d))

            if typ != "moved":
                raise RuntimeError("Navigation failed")

            current = nc

        d = model.untried(target)[0]
        typ, data = parse(conn.send(d))

        if typ == "flag":
            print(data)
            return

        if typ == "blocked":
            model.walls.add((target, d))

        elif typ == "moved":
            nc = (
                target[0] + DELTA[d][0],
                target[1] + DELTA[d][1]
            )

            model.cells.setdefault(nc, data)
            model.add_safe(target, d, nc)
            current = nc

        elif typ == "dead":
            model.fatal.add((target, d))
            print("Trap at", target, d)

            conn.close()
            conn = Conn()
            conn.recv_until()
            current = (0, 0)


if __name__ == "__main__":
    main()
```

**Implementation note:** During the actual run, I also persisted the explored model to JSON after every update. This prevented progress from being lost if the script timed out or crashed.

## 6. Result

The explorer mapped approximately 90+ cells, encountered eight fatal trap directions, and eventually reached the exit.

The server returned:

```text
Exit reached!
Flag: Shaastra{y0u_3sc4p3d_th3_gl4d3_n0w_run_m4z3_runn3r}
```

## 7. Final Flag

```text
Shaastra{y0u_3sc4p3d_th3_gl4d3_n0w_run_m4z3_runn3r}
```

## 8. Key Takeaways

- The `(exits: N)` response revealed the degree of each discovered graph vertex.
- The maze was deterministic across connections, allowing exploration data to be reused.
- Fatal directions could be recorded and avoided in subsequent runs.
- BFS helped locate the nearest unexplored cell using known-safe paths.
- Persisting the graph made exploration resilient to traps and connection failures.

**Conclusion:** The challenge was solved using online graph exploration, BFS pathfinding, and persistent state tracking rather than blind movement or brute force.

## AI Usage Disclosure

- **AI Tool:** ChatGPT
- **Usage:** Challenge analysis, technical explanations, debugging, and writeup preparation.
- **Method:** Chat-based AI assistance only.
- **Agentic AI:** Not used.

**ChatGPT Share Link:** ADD THIS CHALLENGE'S SHARE LINK

