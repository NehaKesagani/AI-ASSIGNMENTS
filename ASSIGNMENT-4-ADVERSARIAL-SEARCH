import math
import random
import time
from dataclasses import dataclass, field

LINES = [(0,1,2),(3,4,5),(6,7,8),(0,3,6),(1,4,7),(2,5,8),(0,4,8),(2,4,6)]

def result(board):
    for a,b,c in LINES:
        if board[a] != '-' and board[a] == board[b] == board[c]:
            return 1 if board[a] == 'X' else -1
    return 0 if '-' not in board else None

def moves(board):
    return [i for i,v in enumerate(board) if v == '-']

def play(board, move, player):
    return board[:move] + player + board[move+1:]

def other(player):
    return 'O' if player == 'X' else 'X'

def show(board):
    for i in range(0,9,3):
        print(' | '.join(board[i:i+3]))
        if i < 6: print('---------')

""" Minimax

"""

# 1. Minimax: exhaustive depth-first search.
def minimax(board, player, stats):
    stats['nodes'] += 1
    value = result(board)
    if value is not None: return value, None
    best, choice = (-math.inf if player == 'X' else math.inf), None
    for move in moves(board):
        value, _ = minimax(play(board, move, player), other(player), stats)
        if (player == 'X' and value > best) or (player == 'O' and value < best):
            best, choice = value, move
    return best, choice

""" Alpha-Beta Search

"""

def alpha_beta(board, player, alpha, beta, stats):
    stats['nodes'] += 1
    value = result(board)
    if value is not None: return value, None
    best, choice = (-math.inf if player == 'X' else math.inf), None
    for move in moves(board):
        value, _ = alpha_beta(play(board, move, player), other(player), alpha, beta, stats)
        if (player == 'X' and value > best) or (player == 'O' and value < best):
            best, choice = value, move
        if player == 'X': alpha = max(alpha, best)
        else: beta = min(beta, best)
        if alpha >= beta:
            stats['cutoffs'] += 1
            break
    return best, choice

"""Heuristic Alpha-Beta

"""

def heuristic(board):
    value = result(board)
    if value is not None: return 100 * value
    score = 0
    for line in LINES:
        cells = [board[i] for i in line]
        x, o = cells.count('X'), cells.count('O')
        if o == 0: score += {0:0,1:1,2:10}[x]
        if x == 0: score -= {0:0,1:1,2:10}[o]
    return score

def heuristic_alpha_beta(board, player, depth, alpha, beta, stats):
    stats['nodes'] += 1
    if result(board) is not None or depth <= 0: return heuristic(board), None
    best, choice = (-math.inf if player == 'X' else math.inf), None
    for move in moves(board):
        value, _ = heuristic_alpha_beta(play(board, move, player), other(player), depth-1, alpha, beta, stats)
        if (player == 'X' and value > best) or (player == 'O' and value < best):
            best, choice = value, move
        if player == 'X': alpha = max(alpha, best)
        else: beta = min(beta, best)
        if alpha >= beta:
            stats['cutoffs'] += 1
            break
    return best, choice

"""Monte-Carlo Tree Search

"""

@dataclass
class Node:
    board: str
    player: str
    parent: object = None
    move: int = None
    children: list = field(default_factory=list)
    visits: int = 0
    reward: float = 0.0
    def __post_init__(self):
        self.untried = moves(self.board) if result(self.board) is None else []
    def uct(self):
        if not self.visits: return math.inf
        sign = 1 if self.parent.player == 'X' else -1
        return sign*self.reward/self.visits + math.sqrt(2*math.log(self.parent.visits)/self.visits)

def mcts(board, player, stats, iterations=5000, seed=42):
    if iterations < 1: raise ValueError('Iterations must be positive')
    if result(board) is not None: return result(board), None
    rng = random.Random(seed)
    root = Node(board, player)
    stats['nodes'] = 1
    for _ in range(iterations):
        node = root
        # Selection
        while not node.untried and node.children:
            node = max(node.children, key=lambda child: child.uct())
        # Expansion
        if node.untried:
            move = rng.choice(node.untried)
            node.untried.remove(move)
            child = Node(play(node.board, move, node.player), other(node.player), node, move)
            node.children.append(child)
            node = child
            stats['nodes'] += 1
        # Simulation
        b, p = node.board, node.player
        while result(b) is None:
            b = play(b, rng.choice(moves(b)), p)
            p = other(p)
            stats['rollout_moves'] += 1
        reward = result(b)
        # Backpropagation (reward always from X perspective)
        while node is not None:
            node.visits += 1
            node.reward += reward
            node = node.parent
    stats['iterations'] = root.visits
    best = max(root.children, key=lambda child: child.visits)
    return best.reward/best.visits, best.move

""" Test cases and execution helpers

"""

ALGORITHMS = ['Minimax', 'Alpha-Beta', 'Heuristic Alpha-Beta', 'MCTS']

def run(name, board, player, depth=3):
    stats = dict(nodes=0, cutoffs=0, iterations=0, rollout_moves=0)
    start = time.perf_counter()
    if name == 'Minimax': score, move = minimax(board, player, stats)
    elif name == 'Alpha-Beta': score, move = alpha_beta(board, player, -math.inf, math.inf, stats)
    elif name == 'Heuristic Alpha-Beta': score, move = heuristic_alpha_beta(board, player, depth, -math.inf, math.inf, stats)
    else: score, move = mcts(board, player, stats)
    return dict(algorithm=name, score=score, move=move, ms=(time.perf_counter()-start)*1000, **stats)

TESTS = [
    ('X immediate win', 'XX-OO----', 'X', 1, 2),
    ('X blocks O', 'OO-X---X-', 'X', 1, 2),
    ('O immediate win', 'XX-OO-X--', 'O', -1, 5),
    ('O blocks X', 'XX--O----', 'O', 0, 2),
    ('Empty board', '---------', 'X', 0, None),
    ('Forced draw', 'XOXXOOOX-', 'X', 0, 8),
    ('Terminal X win', 'XXXOO----', 'O', 1, None),
    ('Terminal O win', 'XX-OOO-X-', 'X', -1, None),
    ('Terminal draw', 'XOXXOOOXX', 'O', 0, None),
]

def demonstrate(name):
    print('\n'+'='*65+'\n'+name.upper()+'\n'+'='*65)
    rows = []
    for label, board, player, expected, target in TESTS:
        out = run(name, board, player)
        move = out['move']
        print('\nTest:', label, '| Player:', player)
        print('Initial board:'); show(board)
        print('Selected move:', move)
        print('Score:', round(out['score'], 4))
        if move is not None:
            print('Updated board:'); show(play(board, move, player))
        print('Nodes:', out['nodes'], '| Cutoffs:', out['cutoffs'], '| Time (ms):', round(out['ms'],3))
        if name == 'MCTS': print('Simulations:', out['iterations'], '| Rollout moves:', out['rollout_moves'])
        if result(board) is not None:
            assert move is None
            optimal = True
        else:
            assert move in moves(board)
            actual = run('Minimax', play(board, move, player), other(player))['score']
            optimal = actual == expected
        if name in ('Minimax','Alpha-Beta'):
            assert out['score'] == expected and optimal
        if name == 'Heuristic Alpha-Beta':
            full = run(name, board, player, depth=len(moves(board)))
            assert full['score'] == 100*expected
        print('Legal/terminal handling: PASS | Optimal move:', 'YES' if optimal else 'NO')
        if target is not None: print('Expected tactical move:', target, '| Match:', move == target)
        rows.append(out)
    return rows

""" Minimax output"""

minimax_results = demonstrate('Minimax')

""" Alpha-Beta output"""

alpha_results = demonstrate('Alpha-Beta')

""" Alpha-Beta  individual output"""

heuristic_results = demonstrate('Heuristic Alpha-Beta')

""" MCTS  output"""

mcts_results = demonstrate('MCTS')

""" Correctness and performance comparison"""

results = dict(zip(ALGORITHMS, [minimax_results, alpha_results, heuristic_results, mcts_results]))
for a,b in zip(results['Minimax'], results['Alpha-Beta']):
    assert a['score'] == b['score'] and b['nodes'] <= a['nodes']
print('\nAll mandatory correctness assertions passed.')
print('MCTS and depth-limited search are evaluated, not assumed optimal.')
print('\nEMPTY BOARD PERFORMANCE COMPARISON')
rows = [results[name][4] for name in ALGORITHMS]
for row in rows:
    print(f"{row['algorithm']:24s} nodes={row['nodes']:7d} time={row['ms']:.3f} ms")
import matplotlib.pyplot as plt
for key, title, ylabel in [('nodes','Search tree node comparison','Nodes (log scale)'),('ms','Execution time comparison','Time (ms)')]:
    plt.figure(figsize=(9,4))
    plt.bar(ALGORITHMS, [row[key] for row in rows])
    if key == 'nodes': plt.yscale('log')
    plt.ylabel(ylabel); plt.title(title); plt.xticks(rotation=15); plt.tight_layout(); plt.show()
print('Note: MCTS counts created tree nodes; other methods count recursive calls. MCTS rollout work is reported separately.')
