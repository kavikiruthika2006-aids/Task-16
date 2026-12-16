# Task 16 – Performance with AI

## Student Marks Analysis – Python Performance Optimization

### 📌 Project Overview

This project demonstrates how Artificial Intelligence (AI) can be used to identify performance bottlenecks, optimize Python code, and measure execution-time improvements.

A Student Marks Analysis program is developed using Python. Initially, an intentionally inefficient implementation is created with repeated iterations, nested loops, repeated calculations, and inefficient searching.

The original program is then analyzed using `cProfile` and `timeit`. AI-assisted optimization techniques are applied to improve performance while maintaining the same functionality and output.

Both implementations are benchmarked using identical datasets and conditions to compare their actual execution times.

### 🎯 Objectives

- Identify slow Python functions.
- Understand performance bottlenecks.
- Use `cProfile` to profile Python programs.
- Measure execution time using `timeit`.
- Generate a large synthetic student dataset.
- Use AI to suggest optimization techniques.
- Reduce unnecessary loops and calculations.
- Compare original and optimized implementations.
- Verify correctness using Pytest.
- Document actual performance improvements.

### 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Program development |
| cProfile | Performance profiling |
| timeit | Execution-time measurement |
| Pytest | Correctness testing |
| AI Tools | Performance optimization suggestions |
| Git & GitHub | Version control |

### 💻 Practical Project

**Project Name:** Student Marks Analysis System

The application processes student marks and performs analysis using two implementations:

1. Original Slow Implementation.
2. Optimized Implementation.

Both programs use the same synthetic dataset and produce equivalent results.

### 🐢 Original Implementation – Performance Bottlenecks

The initial implementation intentionally contains inefficient operations.

**Identified inefficient techniques:**

- Repeated list iteration.
- Unnecessary nested loops.
- Repeated calculations.
- Linear searching for student details.
- Unnecessary intermediate operations.

These operations increase execution time when processing large datasets.

### ⚡ Optimization Techniques

AI is used to suggest improvements to the original implementation.

The following techniques are evaluated:

| Original Approach | Optimized Approach |
|---|---|
| Repeated list searching | Dictionary-based lookup |
| Nested loops | Reduced loop complexity |
| Repeated calculations | Reuse calculated results |
| Unnecessary iterations | Single-pass processing where appropriate |
| Repeated intermediate operations | Efficient data structures |

Only optimizations that are tested and shown to be useful are retained.

### 📊 Performance Testing Concepts

**1. cProfile**

Python's built-in profiling tool is used to identify functions that consume the most execution time.

Example:

```bash
python -m cProfile -s cumulative src/slow_version.py
```

**2. timeit**

The `timeit` module measures how long the original and optimized implementations take to execute.

Example:

```python
import timeit

execution_time = timeit.repeat(
    "analyze_students(data)",
    globals=globals(),
    repeat=5,
    number=1
)

print(execution_time)
```

**3. Pytest**

Pytest is used to verify that both implementations produce equivalent results.

```bash
pytest -v
```

### 📈 Before and After Performance Comparison

The benchmark evaluates both implementations using:

- The same synthetic dataset.
- The same input values.
- The same execution environment.
- The same benchmark conditions.
- Multiple repeated measurements.
- Median execution time.

| Performance Metric | Original | Optimized |
|---|---|---|
| Execution time | Measured baseline | Measured after optimization |
| Dataset size | Identical | Identical |
| Correctness | Tested | Tested |
| Profiling | cProfile | cProfile |
| Benchmarking | timeit | timeit |

**Performance calculations:**

Time Saved:

```text
Time Saved = Before Time - After Time
```

Percentage Improvement:

```text
Percentage Improvement =
((Before Time - After Time) / Before Time) × 100
```

Median execution times are used instead of relying on a single measurement.

If the measured difference is within normal measurement noise, no performance improvement is claimed.

Actual benchmark values are documented in `docs/performance_comparison.md`.

### 📂 Project Structure

```text
Task_17_Performance_With_AI/
│
├── README.md
│
├── src/
│   ├── slow_version.py
│   ├── optimized_version.py
│   └── generate_data.py
│
├── benchmarks/
│   ├── benchmark.py
│   └── profile_results.md
│
├── tests/
│   ├── test_slow_version.py
│   └── test_optimized_version.py
│
├── docs/
│   ├── performance_comparison.md
│   ├── optimization_notes.md
│   └── ai_suggestions_review.md
│
├── learning_notes.md
└── ai_usage.md
```

### 🚀 Installation and Execution

**Step 1: Install Python**

Install Python 3.x and verify:

```bash
python --version
```

**Step 2: Install Required Packages**

```bash
pip install pytest
```

Note: `cProfile` and `timeit` are included in Python's standard library.

**Step 3: Navigate to the Project**

```bash
cd Task_17_Performance_With_AI
```

**Step 4: Generate Synthetic Dataset**

```bash
python src/generate_data.py
```

**Step 5: Run Original Implementation**

```bash
python src/slow_version.py
```

**Step 6: Run Optimized Implementation**

```bash
python src/optimized_version.py
```

**Step 7: Execute Correctness Tests**

```bash
pytest -v
```

**Step 8: Run Performance Benchmark**

```bash
python benchmarks/benchmark.py
```

**Step 9: Profile Original Implementation**

```bash
python -m cProfile -s cumulative src/slow_version.py
```

**Step 10: Profile Optimized Implementation**

```bash
python -m cProfile -s cumulative src/optimized_version.py
```

### 🧪 Testing and Verification

Both implementations are tested using identical student datasets.

Testing verifies:

1. Total marks calculation.
2. Average marks calculation.
3. Highest marks identification.
4. Lowest marks identification.
5. Student searching.
6. Student result analysis.
7. Equivalent output between implementations.
8. Correct handling of empty datasets and edge cases.

Pytest results are documented in the project.

### 📋 Performance Analysis

Performance analysis focuses on:

- Functions consuming the most execution time.
- Number of function calls.
- Repeated calculations.
- Inefficient searching operations.
- Nested loop overhead.
- Execution time before optimization.
- Execution time after optimization.

The profiling results and optimization decisions are documented in:

- `benchmarks/profile_results.md`
- `docs/performance_comparison.md`
- `docs/optimization_notes.md`

### 🤖 AI Usage Disclosure

AI assistance is used to:

1. Identify inefficient Python code.
2. Analyze performance bottlenecks.
3. Suggest efficient algorithms.
4. Recommend suitable data structures.
5. Optimize repeated calculations.
6. Reduce unnecessary loops.
7. Improve code readability.
8. Suggest benchmarking techniques.
9. Review performance comparisons.
10. Prepare technical documentation.

AI-generated optimization suggestions are reviewed, implemented, benchmarked, and tested before acceptance.

### 📚 What I Learned

By completing this project, I gained practical knowledge of:

- Python performance optimization.
- Code profiling using cProfile.
- Execution-time measurement using timeit.
- Unit testing using Pytest.
- Algorithm efficiency.
- Time complexity.
- Dictionary-based searching.
- Loop optimization.
- Reusing calculated results.
- Synthetic dataset generation.
- Median-based benchmarking.
- Performance comparison.
- AI-assisted code optimization.

### 🔐 Best Practices

- Use identical datasets for comparisons.
- Keep benchmark conditions consistent.
- Perform multiple measurements.
- Compare median execution times.
- Verify correctness before accepting optimizations.
- Avoid unnecessary code complexity.
- Do not invent benchmark results.
- Do not claim improvements within measurement noise.
- Document unsuccessful optimization attempts.

### 📌 Conclusion

This project demonstrates how AI can assist developers in identifying and improving inefficient Python code.

By developing a Student Marks Analysis program, profiling the original implementation, applying useful optimization techniques, and measuring actual execution times, the project provides practical experience in performance engineering.

It also demonstrates that code optimization must be supported by profiling evidence, repeatable benchmarks, and correctness testing.

---

**Developed as part of the AI-Assisted Software Development Internship – Task 17.**
