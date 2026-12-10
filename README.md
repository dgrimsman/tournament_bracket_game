# 🏀 Game Theory Tournament Competition
*A probabilistic March-Madness–style bracket competition for the class*

This project simulates a 64-team single-elimination tournament. There will be 2 competitions:  
1. Each student submits **5 brackets**, and we run many simulated tournaments (e.g., 1,000,000). No AI allowed in strategic thinking.
2. Each student submits **5 brackets**, and we run many simulated tournaments (e.g., 1,000,000). AI can be used as much as you want.

Each team receives a strength value `vᵢ ∈ (0,1)` drawn from a probability distribution.  
Game outcomes are probabilistic:

$$
P(i\text{ beats }j\mid v_i,v_j)=\frac{v_i}{v_i+v_j}.
$$

Each bracket earns weighted points depending on the round.  
For each simulated tournament, the **top-scoring bracket(s)** split **1 point** evenly.  
Students are scored by the total number of points accumulated across all tournaments.

---

## 📁 Files Included

### `main.py`
Contains all logic for:
- team strength generation  
- correct 64-team bracket seeding  
- tournament simulation  
- scoring and tie-splitting  
- bracket validation  
- leaderboard calculation  
- text-based bracket viewer  

### `test_brackets.csv`
A small demonstration dataset with 3 valid brackets, one each for three students. It is not a complete competition submission, which requires five brackets per student.

### `submitted_brackets.csv`
The combined submission file read by default when running `main.py`.

### `all_submitted_brackets.csv`
An additional submission dataset. It currently contains invalid brackets and must be reviewed before use in a competition.

---

## 🎯 Tournament Seeding Structure

We use **standard 64-team seeded bracket construction**, ensuring:

- Seed 1 plays Seed 64 in Round 1  
- Seed 1 plays the winner of Seeds 32 vs 33 in Round 2  
- Seed 1 and Seed 2 only meet in the **championship**

The bracket is built recursively using a standard seed-placement algorithm.

Complete first-round game mapping:

| Game | Seeds | Game | Seeds |
|------|-------|------|-------|
| `g1` | 1 vs 64 | `g17` | 2 vs 63 |
| `g2` | 32 vs 33 | `g18` | 31 vs 34 |
| `g3` | 16 vs 49 | `g19` | 15 vs 50 |
| `g4` | 17 vs 48 | `g20` | 18 vs 47 |
| `g5` | 8 vs 57 | `g21` | 7 vs 58 |
| `g6` | 25 vs 40 | `g22` | 26 vs 39 |
| `g7` | 9 vs 56 | `g23` | 10 vs 55 |
| `g8` | 24 vs 41 | `g24` | 23 vs 42 |
| `g9` | 4 vs 61 | `g25` | 3 vs 62 |
| `g10` | 29 vs 36 | `g26` | 30 vs 35 |
| `g11` | 13 vs 52 | `g27` | 14 vs 51 |
| `g12` | 20 vs 45 | `g28` | 19 vs 46 |
| `g13` | 5 vs 60 | `g29` | 6 vs 59 |
| `g14` | 28 vs 37 | `g30` | 27 vs 38 |
| `g15` | 12 vs 53 | `g31` | 11 vs 54 |
| `g16` | 21 vs 44 | `g32` | 22 vs 43 |

Later rounds pair adjacent winners in the same order, with no reseeding. For example:

- `g33`: winner of `g1` vs winner of `g2`.
- `g34`: winner of `g3` vs winner of `g4`.
- `g49`: winner of `g33` vs winner of `g34`.
- `g57`: winner of `g49` vs winner of `g50`.
- `g61`: winner of `g57` vs winner of `g58`.
- `g63`: winner of `g61` vs winner of `g62`.

To print every game and its possible teams, run `python3 -c "from main import print_bracket_mapping; print_bracket_mapping()"` from the repository directory.

---

## 🎲 Team Strength Distributions

For seed $s \in \{1,\ldots,64\}$, define the base mean

$$
m_s = 0.8 - 0.5\frac{s-1}{63}.
$$

For a Beta distribution with mean $m$ and concentration $c$, the parameters are $\alpha=cm$ and $\beta=c(1-m)$. Its density is

$$
f(v;\alpha,\beta)=\frac{v^{\alpha-1}(1-v)^{\beta-1}}{B(\alpha,\beta)},\qquad 0<v<1,
$$

where $B(\alpha,\beta)=\int_0^1 t^{\alpha-1}(1-t)^{\beta-1}\,dt$ is the normalization constant. The team distributions are:

- **Seeds 1–16:** $v_s \sim \mathrm{Beta}(40m_s,40(1-m_s))$, with relatively low variance.
- **Seeds 17–32:** $v_s \sim \mathrm{Beta}(10m_s,10(1-m_s))$, with higher variance.
- **Seeds 33–64:** independently choose a low or high mode with probability $1/2$ each. Define $\ell_s=\max(0.01,m_s-0.175)$ and $h_s=\min(0.99,m_s+0.175)$. In the low mode sample $\mathrm{Beta}(15\ell_s,15(1-\ell_s))$; in the high mode sample $\mathrm{Beta}(15h_s,15(1-h_s))$. The bounds do not activate for the current 64-team parameters.

Each team's strength is sampled independently **once at the start of each tournament** and stays fixed for all its games in that tournament. All brackets are scored against the same simulated tournament. Fresh strengths are sampled for the next tournament.

---

## ⚔️ Game Outcome Rule

Game outcomes follow:

$$
P(i\text{ beats }j\mid v_i,v_j)=\frac{v_i}{v_i+v_j}.
$$

Each game uses a fresh random draw with the probability above, based on the fixed strengths for that tournament. This gives the team with higher sampled strength a higher win probability while still allowing upsets.

---

## 🧮 Scoring System

Points for each correct prediction:

| Round         | Games | Points |
|---------------|--------|--------|
| Round of 64   | 32     | 1      |
| Round of 32   | 16     | 2      |
| Sweet 16      | 8      | 4      |
| Elite Eight   | 4      | 8      |
| Final Four    | 2      | 16     |
| Championship  | 1      | 32     |

Only a correct winning seed in the corresponding game earns points. Each round contributes at most 32 points, so a perfect bracket scores **192 points**. These bracket scores determine the winners of a tournament; they are separate from the competition points awarded below.

---

## 🏆 Tournament-Level Point Splitting

In each simulated tournament:

1. Compute bracket scores.
2. Let `S*` be the max score.
3. Let `T` be all brackets that achieved `S*`.
4. Each tied top-scoring bracket receives $1/|T|$ competition points; every other bracket receives zero:

$$
\mathrm{CompetitionPoints}(b)=
\begin{cases}
1/|T| & b\in T,\\
0 & b\notin T.
\end{cases}
$$

Examples:

- 1 best bracket → earns **1.0** point  
- 4 tied → each earns **0.25**  
- 10 tied → each earns **0.1**

Ties are split among **brackets**, including multiple brackets from the same student. A student holding two of three tied winning brackets earns **2/3 point** in that tournament. Student leaderboard totals sum the competition points earned by all five of their brackets across all simulated tournaments. The objective is to maximize that total; a bracket's expected weighted score alone does not determine its competition winnings.

---

## 📥 Bracket Submission Format

Students submit two CSV files (one for the no-AI competition and one for the yes-AI competition) with the following format:

```
student,bracket_name,g1,g2,...,g63
```

Where:

- `student` = name or ID  
- `bracket_name` = label (A, B, C, …), unique within that student's submission for that competition
- `g1` … `g63` are the predicted winning **seed numbers (1–64)**

Each student must supply **exactly five rows in each competition's file**, using one consistent student name or ID. Bracket names may be reused in the other competition.

The CSV loader rejects missing required columns, non-integer or out-of-range seed values, and structurally impossible predictions. A predicted winner must be one of the two teams in that game, as determined by your earlier predictions. **The current code does not enforce five brackets per student or unique bracket names**; check those requirements separately. Extra columns are not rejected, so use exactly the displayed 65-column format.

Game order:

- Round of 64 → `g1`–`g32`  
- Round of 32 → `g33`–`g48`  
- Sweet 16 → `g49`–`g56`  
- Elite Eight → `g57`–`g60`  
- Final Four → `g61`–`g62`  
- Championship → `g63`  

---

## 📝 Example Bracket File (`test_brackets.csv`)

These three structurally valid brackets demonstrate the CSV format. They match the included `test_brackets.csv`; each student would need five rows for a complete competition submission.

```csv
student,bracket_name,g1,g2,g3,g4,g5,g6,g7,g8,g9,g10,g11,g12,g13,g14,g15,g16,g17,g18,g19,g20,g21,g22,g23,g24,g25,g26,g27,g28,g29,g30,g31,g32,g33,g34,g35,g36,g37,g38,g39,g40,g41,g42,g43,g44,g45,g46,g47,g48,g49,g50,g51,g52,g53,g54,g55,g56,g57,g58,g59,g60,g61,g62,g63
alice,A,1,32,16,17,8,25,9,24,4,29,13,20,5,28,12,21,2,31,15,18,7,26,10,23,3,30,14,19,6,27,11,22,1,16,8,9,4,13,5,12,2,15,7,10,3,14,6,11,1,8,4,5,2,7,3,6,1,4,2,3,1,2,1
bob,A,64,33,49,48,57,40,56,41,61,36,52,45,60,37,53,44,63,34,50,47,58,39,55,42,62,35,51,46,59,38,54,43,64,49,57,56,61,52,60,53,63,50,58,55,62,51,59,54,64,57,61,60,63,58,62,59,64,61,63,62,64,63,64
charlie,A,64,33,16,17,57,25,56,24,4,36,52,45,5,37,53,21,63,34,50,47,7,39,55,42,3,30,14,46,59,38,11,43,64,17,25,56,36,52,37,21,63,50,39,55,3,46,59,43,64,56,52,37,63,39,46,43,64,37,39,43,37,43,43
```

---

## ✅ Validating Your Brackets

From the repository directory, validate all rows in a CSV without running any tournaments:

```sh
python3 -c "from main import read_brackets_from_csv; brackets = read_brackets_from_csv('test_brackets.csv'); print(f'Validated {len(brackets)} brackets')"
```

Replace `test_brackets.csv` with your submission filename. The loader raises an error on the first invalid row. It reads seed numbers 1–64 and converts them to internal team indices 0–63.

For a single bracket in Python, call `validate_bracket(winners)` from `main`. It expects a list of 63 **0-based indices**, returns `None` for a valid bracket, and raises `ValueError` otherwise. If your picks are seed numbers 1–64, convert them with `validate_bracket([seed - 1 for seed in picks])`. There are no separate 1-based validation helper functions in the current code.

Remember to check the number of rows per student and the uniqueness of bracket names separately.

---

## 🧪 Running the Simulation

Use Python 3.7 or newer; the script uses only the Python standard library. From the repository directory, run:

```sh
python3 main.py
```

By default, the script reads `submitted_brackets.csv`, displays one sample tournament, and runs **1,000,000 tournaments**. The sample viewer shows sampled strengths, actual and predicted winners, correctness marks, round scores, and the total bracket score. The final output lists bracket competition points and the student leaderboard.

The main block sets `brackets_path`, `NUM_TOURNAMENTS`, and the competition random seed (currently `22`). The viewer uses a separate seed (`123`), so its sample is separate from the competition run. A fixed seed reproduces a run for the same inputs and Python environment. Reduce the number of tournaments for a quick trial.

### Running the two competitions separately

Combine all students' no-AI submissions into one CSV and all AI-allowed submissions into another. Run each competition separately against its own combined file. The code has no competition-type column or automatic separation; combining both competitions in one run would put their brackets in the same contest.

To select a file and simulation count without editing the Python source, start a Python session with `python3` from the repository directory and enter the following, replacing the filename and count as needed:

```python
from main import read_brackets_from_csv, run_competition

brackets = read_brackets_from_csv("test_brackets.csv")
bracket_points, student_points = run_competition(
    brackets, num_tournaments=1000, seed=22
)
for student, points in sorted(
    student_points.items(), key=lambda entry: entry[1], reverse=True
):
    print(f"{student}: {points:.3f}")
```

Use each competition's combined file in a separate call. The sample above uses the demonstration CSV for a quick trial, not a complete set of competition submissions.
