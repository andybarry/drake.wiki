I'm assuming you have already [loaded and simluated your URDF](https://github.com/andybarry/flight/wiki/Tutorial:-Simulating-a-URDF).

1. Say you have an airplane or ground robot.  You want Drake to simulate its `(x, y, z, yaw, pitch, roll)` coordinates:

  ```
  options.floating = true
  r = RigidBodyManipulator('urdf/robots/TBSC_assembly_urdf2.URDF', options)
  v = r.constructVisualizer
  ```

2. Now when you run `v.inspector()` you'll see 6 extra sliders for `(x, y, z, yaw, pitch, roll`.  When you move the sliders, you'll see 12 new states for the six above and their derivatives.

3. To make our simulation more exciting, let's add an initial velocity.  In Drake, we always list states in this order: `state1 state2 state1_dot state2_dot`.  So for a floating base model, you have `(x, y, z, roll, pitch, yaw, other_state1, other_state2, x_dot, y_dot, z_dot, roll_dot...)`

  Add an inital velocity in **x0** (in this case, I have 3 extra states):

  `x0 = [0; 0; 0; 0; 0; 0; 0; 0; 0; 5; 0; 0; 0; 0; 0; 0; 0; 0]`

4. Now simulate and visualize:

  `[ytraj, xtraj] = r.simulate([0 1], x0)`

  `v.playback(xtraj)`