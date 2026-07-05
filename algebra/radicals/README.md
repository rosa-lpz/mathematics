```python
import math
import cmath
import numpy as np
import sympy as sp

# 1. math
print("Math sqrt(50):", math.sqrt(50))
print("Math cube root of 27:", math.pow(27, 1/3))

# 2. numpy
arr = np.array([4, 9, 16])
print("Numpy sqrt:", np.sqrt(arr))
print("Numpy cbrt:", np.cbrt([8, 27, 64]))

# 3. sympy (Symbolic)
# Simplify radical
expr1 = sp.sqrt(50)
print("Sympy simplify sqrt(50):", expr1) # Should be 5*sqrt(2)

# Cube root exactly
expr2 = sp.Rational(27)**(sp.Rational(1, 3))
print("Sympy cube root 27:", expr2)
expr3 = sp.RootOf(x**3 - 27, 0) # or just x**(1/3)
print("Sympy cube root x:", sp.root(x := sp.Symbol('x'), 3))

# Solve equation with radical
x = sp.Symbol('x')
eq = sp.Eq(sp.sqrt(x + 5) - 3, 0)
sol = sp.solve(eq, x)
print("Sympy solve sqrt(x+5) - 3 = 0:", sol)

eq2 = sp.Eq(sp.sqrt(x) + x, 6)
sol2 = sp.solve(eq2, x)
print("Sympy solve sqrt(x) + x = 6:", sol2)



```

```text
Traceback (most recent call last):
  File "<xbox-string>", line 23, in <module>
    expr3 = sp.RootOf(x**3 - 27, 0) # or just x**(1/3)
NameError: name 'x' is not defined


```

```python
import math
import cmath
import numpy as np
import sympy as sp

# 1. math
print("Math sqrt(50):", math.sqrt(50))
print("Math cube root of 27:", math.pow(27, 1/3))

# 2. numpy
arr = np.array([4, 9, 16])
print("Numpy sqrt:", np.sqrt(arr))
print("Numpy cbrt:", np.cbrt([8, 27, 64]))

# 3. sympy (Symbolic)
x = sp.Symbol('x')
# Simplify radical
expr1 = sp.sqrt(50)
print("Sympy simplify sqrt(50):", expr1) # Should be 5*sqrt(2)

# Cube root exactly
expr2 = sp.root(27, 3)
print("Sympy cube root 27:", expr2)

# Solve equation with radical
eq = sp.Eq(sp.sqrt(x + 5) - 3, 0)
sol = sp.solve(eq, x)
print("Sympy solve sqrt(x+5) - 3 = 0:", sol)

eq2 = sp.Eq(sp.sqrt(x) + x, 6)
sol2 = sp.solve(eq2, x)
print("Sympy solve sqrt(x) + x = 6:", sol2)



```

```text
Math sqrt(50): 7.0710678118654755
Math cube root of 27: 3.0
Numpy sqrt: [2. 3. 4.]
Numpy cbrt: [2. 3. 4.]
Sympy simplify sqrt(50): 5*sqrt(2)
Sympy cube root 27: 3
Sympy solve sqrt(x+5) - 3 = 0: [4]
Sympy solve sqrt(x) + x = 6: [4]


```

```python
import cmath
print("cmath sqrt(-4):", cmath.sqrt(-4))



```

```text
cmath sqrt(-4): 2j


```

In Python, "solving radicals" can mean a few different things depending on your goals: calculating numerical values, handling complex numbers, processing arrays, or solving algebraic equations symbolically.

Below are examples using four different Python libraries tailored to these specific use cases.

---

### 1. The `math` Library (Built-in)

The standard `math` library is best for quick, **numerical evaluations** of real numbers. It provides a direct function for square roots and can handle any $n$-th root using exponentiation.

```python
import math

# 1. Square Root: √50
sqrt_val = math.sqrt(50)
print(f"Square root of 50: {sqrt_val}")  # Output: 7.0710678118654755

# 2. Cube Root: ∛27
cube_root = math.pow(27, 1/3)
print(f"Cube root of 27: {cube_root}")    # Output: 3.0

# 3. Generic n-th Root: ⁴√256
fourth_root = math.pow(256, 1/4)
print(f"Fourth root of 256: {fourth_root}") # Output: 4.0

```

---

### 2. The `cmath` Library (Built-in)

If you try to find the square root of a negative number using `math.sqrt()`, Python will throw a `ValueError`. To solve radicals that result in **complex numbers**, use the `cmath` (complex math) library.

```python
import cmath

# Square root of a negative number: √(-4)
complex_sqrt = cmath.sqrt(-4)
print(f"Square root of -4: {complex_sqrt}")  # Output: 2j (which represents 2i)

```

---

### 3. The `numpy` Library

If you need to calculate radicals across **arrays, lists, or datasets** efficiently, `numpy` is the standard choice because it performs vectorized operations.

```python
import numpy as np

# Create an array of numbers
arr = np.array([4, 9, 16, 25])

# 1. Element-wise Square Root
print("Square roots:", np.sqrt(arr))   # Output: [2. 3. 4. 5.]

# 2. Element-wise Cube Root
cube_arr = np.array([8, 27, 64])
print("Cube roots:", np.cbrt(cube_arr)) # Output: [2. 3. 4.]

# 3. Element-wise generic n-th root (e.g., 4th root)
print("Fourth roots:", np.power(arr, 1/4))

```

---

### 4. The `sympy` Library (Symbolic Math)

`sympy` is the most powerful library for working with radicals algebraically. Instead of providing decimal approximations, it allows you to **simplify expressions exactly** and **solve radical equations**.

#### A. Exact Simplification

Instead of evaluating $\sqrt{50}$ as `7.071...`, `sympy` will simplify it exactly to $5\sqrt{2}$.

```python
import sympy as sp

# Exact Square Root
expr1 = sp.sqrt(50)
print("Exact √50:", expr1)  # Output: 5*sqrt(2)

# Exact Cube Root
expr2 = sp.root(27, 3)
print("Exact ∛27:", expr2)  # Output: 3

```

#### B. Solving Radical Equations

You can use `sympy` to find the value of $x$ in an equation containing radicals.

**Example 1:** Solve $\sqrt{x + 5} - 3 = 0$

```python
import sympy as sp

x = sp.Symbol('x')

# Define the equation: sqrt(x + 5) - 3 = 0
equation1 = sp.Eq(sp.sqrt(x + 5) - 3, 0)

# Solve for x
solution1 = sp.solve(equation1, x)
print("Solution to √(x + 5) - 3 = 0 is:", solution1)  # Output: [4]

```

**Example 2:** Solve $\sqrt{x} + x = 6$

```python
# Define the equation: sqrt(x) + x = 6
equation2 = sp.Eq(sp.sqrt(x) + x, 6)

# Solve for x (SymPy automatically filters out extraneous solutions)
solution2 = sp.solve(equation2, x)
print("Solution to √x + x = 6 is:", solution2)  # Output: [4]

```

### Summary of which to use:

* Use **`math`** for basic individual numbers.
* Use **`cmath`** if you expect negative inputs and complex outputs ($i$).
* Use **`numpy`** if you are dealing with arrays or matrices of data.
* Use **`sympy`** if you are doing math homework, simplifying algebra, or solving for a variable like $x$.