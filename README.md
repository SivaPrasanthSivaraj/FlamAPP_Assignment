# FlamApp Assignment

This repository contains the solution notebook and data for fitting the given `xy_data.csv` points to the parametric curve.

## Files

- `xy_data.csv` - input data containing the observed `x` and `y` points.
- `initial.ipynb` - initial notebook work.
- `main.ipynb` - final notebook with the fitting code, plots, explanation, and Desmos check.

## Explanation of Process

First I loaded the `xy_data.csv` file and plotted the points. From the plot it was clear that the points are not random, they are following the given parametric curve. The unknown values in the equation are `theta`, `M`, and `X`, so the aim was to estimate these three values.

The method I used is **projection-based parameter fitting with staged random search**. I chose this method because the given equation is a rotated and shifted curve. The data only gives `x` and `y` values, but it does not give the corresponding `t` values. So instead of directly guessing `t` for every point, I used projection to estimate `t` from each data point for a given `theta` and `X`.

The given equation is:

```text
x = t cos(theta) - exp(M|t|) sin(0.3t) sin(theta) + X
y = 42 + t sin(theta) + exp(M|t|) sin(0.3t) cos(theta)
```

Here `t` controls movement along the main curve. The term `exp(M|t|) sin(0.3t)` gives the wave-like side offset. The parameter `theta` rotates the curve, `M` controls the growth of the wave amplitude, and `X` shifts the curve in the x direction.

The function `projected_coordinates()` is used to convert the given `x` and `y` points into the curve's own direction. For a guessed `theta` and `X`, it estimates `t` using:

```text
t = (x - X) cos(theta) + (y - 42) sin(theta)
```

The same function also calculates the observed side offset of the point:

```text
offset = -(x - X) sin(theta) + (y - 42) cos(theta)
```

This is useful because if the guessed parameters are correct, this observed offset should match the wave part of the equation.

The function `curve_offset()` calculates the expected wave offset from the equation:

```text
predicted offset = exp(M|t|) sin(0.3t)
```

The function `parameter_loss()` compares the observed offset and the predicted offset. I used absolute error because the assignment mentions L1 distance. So the main fitting error is:

```text
sum(|observed offset - predicted offset|)
```

I also added a penalty when the estimated `t` value went outside the allowed range `6 < t < 60`. This was needed because some parameter values can fit the shape partly but produce invalid `t` values.

For finding the parameters, I searched inside the allowed ranges:

```text
0 < theta < 50 degrees
-0.05 < M < 0.05
0 < X < 100
```

The main `for` loop performs the staged random search. In the first stage, it generates many random values for `theta`, `M`, and `X` from the full allowed range. For every generated set of parameters, it calls `parameter_loss()` and checks whether the new loss is smaller than the current best loss.

If a better loss is found, the code updates:

```text
best_loss
best_parameters
```

After the first broad search, the next stages search near the best parameters found so far. The search range becomes smaller each time because of `search_scale`. This is why the result improves step by step. The first stage is used to find the approximate area of the answer, and the later stages are used to refine the values.

The `search_history` list stores the best result after each stage. I used it so that the improvement can be checked instead of only seeing the final answer.

After the search, I used the best values of `theta`, `M`, and `X` to generate the final curve for `t` values from 6 to 60. Then I plotted the predicted curve on top of the original data points. The visual overlap was very close.

The best values obtained were:

```text
theta = 30.005323 degrees
theta = 0.523692 radians
M = 0.030006
X = 55.005063
```

The L1 values from the notebook are:

```text
L1 distance = 3.978138
mean L1 distance = 0.002652
```

Since the mean L1 distance is very small, the predicted curve is very close to the given data points. So I used these values as the final estimated parameters.

## Desmos Equation Used for Checking

At the end, I also wrote the final curve in Desmos format to check the shape manually. I used the estimated values from the notebook:

```text
theta = 0.523692
M = 0.030006
X = 55.005063
```

The equation I used in Desmos was:

```text
\left(t\cos(0.523692)-e^{0.030006|t|}\sin(0.3t)\sin(0.523692)+55.005063, 42+t\sin(0.523692)+e^{0.030006|t|}\sin(0.3t)\cos(0.523692)\right)
```

with the range:

```text
6 < t < 60
```

I used Desmos only as a final visual check, not as the main solving method. After plotting this equation, the curve followed the same shape as the points from the CSV file. This gave me confidence that the parameter values found from the code were correct.
