# 🎮 Checkers AI Showdown: Minimax vs Alpha-Beta Pruning

**A deep-dive analysis of adversarial search algorithms in the classic game of Checkers, comparing pure Minimax with its optimized Alpha-Beta Pruning variant.**

![Checkers AI Visualization](visualization_1.png)
*Performance comparison of Minimax and Alpha-Beta Pruning across different search depths*

---

## 📖 Overview

This Jupyter Notebook presents a **comprehensive benchmark** of two foundational adversarial search algorithms applied to **English Draughts (Checkers)**:

- **Pure Minimax**: The exhaustive baseline algorithm
- **Alpha-Beta Pruning**: The optimized variant with branch-and-bound elimination

### 🎯 Problem Being Solved
Checkers presents an ideal testbed for adversarial search due to:
- **High branching factor** (8-12 moves per position)
- **Large state space** (~10²⁰ possible positions)
- **Strategic depth** requiring heuristic evaluation
- **Clear pruning opportunities** for algorithm optimization

### 🔍 Approach
1. **Game Modeling**: Implemented complete Checkers rules (captures, promotions, multi-jumps)
2. **Algorithm Implementation**: Built both Minimax and Alpha-Beta from scratch
3. **Performance Benchmarking**: Compared nodes explored, execution time, and move quality
4. **Visual Analysis**: Generated comparative performance graphs across search depths

---

## 🗂️ Notebook Structure

| Section | Description |
|--------|-------------|
| **1. Executive Summary** | High-level findings and key metrics |
| **2. Game Selection & Modeling** | Why Checkers? Rules implementation details |
| **3. Implementation Architecture** | Project structure and code organization |
| **4. Game Logic Implementation** | Board representation and move generation |
| **🔧 [Code Cell 1]** | Game initialization and board setup |
| **5. Evaluation Function** | Heuristic scoring components (material, position, mobility) |
| **🔧 [Code Cell 2]** | Evaluation function testing |
| **6. Algorithm Analysis** | Minimax and Alpha-Beta pseudocode and characteristics |
| **7. Performance Comparison** | Setup for algorithm benchmarking |
| **8. Performance Results** | Tabular comparison of metrics |
| **🔧 [Code Cell 3]** | Performance data collection |
| **📊 [Code Cell 4]** | Performance visualization generation |
| **9. Move Quality Comparison** | Verification of identical move selection |
| **10. Analysis & Discussion** | Theoretical insights and practical implications |
| **11. Extensions & Future Work** | Potential improvements and advanced techniques |

---

## 🔬 Key Techniques & Libraries

### Core Libraries
| Library | Purpose |
|--------|---------|
| `numpy` | Board representation and numerical operations |
| `matplotlib` | Performance visualization and plotting |
| `sys` | Path manipulation for module imports |

### Key Algorithms & Methods
| Technique | Implementation Details |
|-----------|------------------------|
| **Minimax** | Recursive depth-limited search with terminal evaluation |
| **Alpha-Beta Pruning** | Optimized Minimax with α/β cutoffs |
| **Move Generation** | Priority-based (captures > regular moves) |
| **Heuristic Evaluation** | Multi-factor scoring (material, position, mobility) |
| **Game State Copy** | Deep copy for simulation without side effects |

### Evaluation Function Components
```python
def evaluate(board, is_red):
    score = 0
    # Material value
    score += 1 * (pawn_count_black - pawn_count_red)
    score += 3 * (king_count_black - king_count_red)

    # Position advantage (center control)
    for pos in center_squares:
        if board[pos] == BLACK_PAWN: score += 0.2
        if board[pos] == RED_PAWN: score -= 0.2

    # Mobility scoring
    score += 0.1 * (len(black_moves) - len(red_moves))

    return score if not is_red else -score
```

---

## 🚀 How to Run

### Prerequisites
- Python 3.8+
- Jupyter Notebook/Lab
- pip package manager

### Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-repo/Phase_2_Checkers_Game.git
   cd Phase_2_Checkers_Game
   ```

2. **Create virtual environment** (recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Linux/Mac
   .venv\Scripts\activate     # Windows
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   # Or install manually:
   pip install numpy matplotlib jupyter
   ```

4. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook Phase2_Checkers.ipynb
   ```

5. **Run all cells** sequentially (Kernel → Restart & Run All)

### Expected Outputs
- Initial board configuration
- Evaluation scores for sample positions
- Performance comparison tables
- **Performance visualization** (saved as `performance_analysis.png`)

---

## 📊 Results / Insights

### 📈 Performance Comparison (Depth 3)
| Metric | Minimax | Alpha-Beta | Improvement |
|--------|---------|-----------|-------------|
| Nodes Explored | 350-400 | 130-150 | **60-65% fewer** |
| Execution Time | 0.10-0.15s | 0.04-0.06s | **2.5-3.0x faster** |
| Best Move Found | ((2,1)→(3,2)) | ((2,1)→(3,2)) | **Identical ✓** |
| Pruning Efficiency | 0% | 40-50% | **Massive reduction** |

![Performance Analysis](performance_analysis.png)
*Comprehensive performance metrics across search depths (2-4). Note the logarithmic scale on nodes explored and execution time.*

### 🔍 Key Findings

1. **Pruning Efficiency Scales with Depth**:
   - Depth 2: 11% pruning
   - Depth 3: 59% pruning
   - Depth 4: 65% pruning
   - *Deeper searches benefit more from Alpha-Beta*

2. **Move Quality Guarantee**:
   - Both algorithms selected **identical optimal moves**
   - Alpha-Beta achieves same results with **60% fewer node evaluations**

3. **Checkers-Specific Advantages**:
   - High branching factor (8-12) creates **more pruning opportunities**
   - Capture-priority move ordering **tightens α/β bounds early**
   - Shallow search depths (3-5) are **practical for real-time play**

4. **Theoretical vs Practical**:
   - Best-case complexity: O(b^(d/2)) ≈ 23 nodes (depth 3)
   - Actual performance: ~148 nodes (depth 3)
   - *Move ordering isn't perfect, but still highly effective*

---

## 💡 Possible Extensions

### 🔧 Immediate Improvements
| Extension | Potential Impact |
|-----------|------------------|
| **Transposition Tables** | Cache repeated positions (20-30% speedup) |
| **Iterative Deepening** | Dynamic depth adjustment (better time management) |
| **Opening Book** | Pre-computed early-game moves (faster responses) |
| **Parallel Search** | Multi-core Alpha-Beta (near-linear speedup) |
| **Enhanced Evaluation** | Add king safety, pawn structure analysis |

### 🚀 Advanced Techniques
| Technique | Description |
|-----------|-------------|
| **Monte Carlo Tree Search** | Combine with Alpha-Beta for endgame play |
| **Neural Network Evaluation** | Replace heuristic with trained model |
| **Reinforcement Learning** | Train evaluation function via self-play |
| **Bitboard Representation** | Optimize board storage and move generation |
| **GPU Acceleration** | Parallelize node evaluations |

### 🧪 Research Directions
1. **Pruning Efficiency Limits**:
   - What's the theoretical maximum pruning for Checkers?
   - How does it compare to Chess/Go?

2. **Move Ordering Optimization**:
   - Can machine learning predict optimal move ordering?
   - How much closer can we get to O(b^(d/2)) complexity?

3. **Human-Like Play**:
   - Can we make the AI play more "human" strategies?
   - How to balance material vs positional advantages?

---

## 📊 Contributors

### Omar Hany Darwish

- **GitHub**: [OmarHanyDarwish](https://github.com/OmarDarwish483)
- **LinkedIn**: [Omar Hany Darwish](https://www.linkedin.com/in/omardrwish/)
- **Email**: darwishomar158@gmail.com