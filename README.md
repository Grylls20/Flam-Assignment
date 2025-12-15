Project: Interactive Bézier Rope

OVERVIEW
- Interactive visualization of a Cubic Bézier curve that behaves like a physical rope.
- Desktop Mode:
  - The rope can be pulled using the mouse.
- Mobile Mode:
  - The rope responds to phone tilt using the gyroscope.


MOBILE EXECUTION NOTES
- Modern browsers block sensor access on insecure origins.
- Opening the project using file:// will NOT work.
- The project must be hosted on an HTTPS-enabled server such as:
  - GitHub Pages
  - Netlify
  - Any secure web server
- iOS Requirement:
  - The user must tap the "Start" button to grant DeviceOrientationEvent permission.


MATH IMPLEMENTATION
- The Bézier curve is implemented manually without any external math or graphics libraries.
- A Cubic Bézier curve is defined using four control points: P0, P1, P2, P3.

BÉZIER CURVE FORMULA
- B(t) = (1 - t)^3 P0
         + 3(1 - t)^2 t P1
         + 3(1 - t) t^2 P2
         + t^3 P3
- The parameter t is iterated from 0 to 1.
- Points on the curve are computed for each t value.
- Consecutive points are connected using line segments to render the curve.


TANGENT CALCULATION
- Tangents are computed using the first derivative of the Bézier equation, B'(t).
- The resulting vector represents the local direction of the curve.
- Each tangent vector is normalized to unit length.
- Normalized tangents are rendered as blue lines along the curve to visualize slope and direction.


PHYSICS MODEL
- Physics is applied only to the middle control points P1 and P2.
- The goal is to simulate a heavy, flexible rope rather than instant snapping behavior.

SPRING FORCE
- A spring force based on Hooke’s Law is used.
- The force magnitude increases with distance from the target position.
- Formula:
  Force = (TargetPosition - CurrentPosition) * Stiffness

DAMPING (FRICTION)
- To prevent infinite oscillation, damping is applied.
- Velocity is multiplied by 0.92 every frame.
- This simulates air resistance and gradual energy loss.


DESIGN DECISIONS
- Fixed anchor points are colored Red.
- Physics-controlled points are colored Green.
- Tangent vectors are colored Blue.
- This color scheme improves visual clarity and debugging.


INPUT HANDLING
- Mouse Input:
  - Mouse position is mapped directly to canvas coordinates.
- Gyroscope Input:
  - Device tilt values (beta and gamma) are used.
  - Tilt is mapped to X and Y movement.
  - Input values are multiplied by 10 to increase sensitivity.
  - Allows full interaction without extreme device rotation.


REFERENCES
- Cubic Bézier curve mathematics:
  - Wikipedia
- Device orientation and permission handling:
  - MDN Web Docs