# Fast Approximation to the Spherical Linear Interpolation Function

**Publication:** US 2003/0195907 A1

## Summary

This application describes a faster approximation to spherical linear interpolation (Slerp), the operation commonly used to interpolate smoothly between two orientation quaternions. Exact Slerp evaluates trigonometric functions and is relatively expensive on processors of the period. The proposed method retains Slerp's useful rotational behavior while replacing its two trigonometric weighting functions with bivariate polynomial approximations.

The method obtains beginning and ending quaternions, evaluates a separate scaling polynomial for each endpoint, multiplies each quaternion by its scale, and adds the products to form the interpolated quaternion. The polynomial variables account for both interpolation position and the relationship between the endpoint quaternions. The disclosure develops the approximation from the symmetry of the Slerp weights and discusses selecting polynomial degree and coefficients to trade computation cost against angular error.

## Key ideas

- Approximate the two Slerp scale factors directly rather than approximate the final quaternion component by component.
- Use polynomial forms that depend on interpolation position and the dot-product-derived separation of the endpoint quaternions.
- Preserve a simple multiply-and-add evaluation path suitable for real-time animation and graphics.

## Scope and significance

The claims cover forming an interpolated quaternion from endpoint products whose scale functions are polynomial approximations, including particular bivariate forms and coefficient-generation techniques. The practical objective is near-Slerp orientation quality with substantially less arithmetic, especially where many animated objects or joints must be updated each frame.
