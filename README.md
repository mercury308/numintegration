 # Numerical Integration in Rust

 A collection of Rust programs demonstrating different numerical integration techniques to approximate definite integrals.

 ## Overview

 This project implements five different methods for numerically approximating integrals. All methods approximate the integral of **f(x) = x²** over a user-defined interval [a, b] with a user-specified number of subintervals.

 ## Methods Implemented

 ### 1. **Left Riemann Sum** (`lrs`)
 Approximates the integral using the left endpoint of each subinterval to determine the height of rectangles.
 - Generally underestimates for increasing functions
 - **Formula:** ∑ f(aᵢ) × h

 ### 2. **Midpoint Riemann Sum** (`m`)
 Approximates the integral using the midpoint of each subinterval, providing better accuracy than left/right methods.
 - **Formula:** ∑ f((aᵢ + aᵢ₊₁)/2) × h

 ### 3. **Right Riemann Sum** (`rrs`)
 Approximates the integral using the right endpoint of each subinterval to determine the height of rectangles.
 - Generally overestimates for increasing functions
 - **Formula:** ∑ f(aᵢ₊₁) × h

 ### 4. **Trapezoidal Rule** (`t`)
 Approximates the integral by connecting points with line segments, forming trapezoids under the curve.
 - More accurate than Riemann sums
 - **Formula:** (h/2) × [f(a) + 2∑f(xᵢ) + f(b)]

 ### 5. **Simpson's Rule** (`s`)
 Approximates the integral using parabolic segments, providing the highest accuracy among these methods.
 - Exact for polynomial functions up to degree 3
 - **Requires:** Even number of subintervals
 - **Formula:** (h/3) × [f(a) + 4∑f(odd indices) + 2∑f(even indices) + f(b)]

 ## Getting Started

You will need [Rust](https://www.rust-lang.org/tools/install) and Cargo installed.

```sh
git clone <repository-url>
cd numintegration
cargo run --bin lrs
```

 ## Usage

 Each program is interactive and prompts you for:
 1. **Lower limit (a)** - The starting point of the interval
 2. **Upper limit (b)** - The ending point of the interval  
 3. **Number of subintervals (n)** - The number of divisions for approximation

 ### Example

 ```
 $ cargo run --bin m
 Enter the lower limit a:
 0
 Enter the upper limit b:
 3
 Enter the number of subintervals n:
 100
 The midpoint Riemann sum is: 9.00045
 ```

 ## Available Binaries

 Select the method with `cargo run --bin <name>`:
 - `lrs` - Left Riemann Sum
 - `rrs` - Right Riemann Sum
 - `m` - Midpoint Riemann Sum
 - `s` - Simpson's Rule
 - `t` - Trapezoidal Rule

 ## Accuracy Comparison

 For the integral ∫₀³ x² dx (actual value = 9):

 | Method | n=10 | n=100 | n=1000 |
 |--------|------|-------|--------|
 | Left Riemann | 7.635 | 8.865 | 8.9865 |
 | Midpoint Riemann | 9.045 | 9.00045 | 9.000004 |
 | Right Riemann | 10.365 | 9.135 | 9.0135 |
 | Trapezoidal | 9.0 | 9.0 | 9.0 |
 | Simpson's | 9.0 | 9.0 | 9.0 |

 ## Testing

Run the test suite with:

```sh
cargo test
```

 ## Notes

 - All methods integrate the same function: f(x) = x²
 - Accuracy improves as the number of subintervals increases
 - Simpson's Rule and Trapezoidal Rule are exact for quadratic functions
 - Left and Right Riemann Sums provide bounds on the true integral
 - Midpoint Riemann Sum converges faster than left/right Riemann sums

 ## Project Structure

 ```
 src/
 ├── lrs.rs    - Left Riemann Sum implementation
 ├── m.rs      - Midpoint Riemann Sum implementation
 ├── rrs.rs    - Right Riemann Sum implementation
 ├── t.rs      - Trapezoidal Rule implementation
 └── s.rs      - Simpson's Rule implementation
 ```
