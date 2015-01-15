1. Create a [RigidBodyManipulator](http://drake002.csail.mit.edu/drake/doxygen/class_rigid_body_manipulator.html) with the URDF:

  `r = RigidBodyManipulator('urdf/robots/TBSC_assembly_urdf2.URDF')`

2. Create a [visualizer](http://drake002.csail.mit.edu/drake/doxygen/class_visualizer.html) object:

  `v = r.constructVisualizer`

3. Inspect the URDF to make sure all the joints move like you want:

  `v.inspector()`

    Look at the output of the inspector to determine the initial condition vector for your robot:

    ```
x =

     0
     0
     0
     0
     0
     0
```

4. Define **x0** to be an initial condition with the same length as the output of the inspector:

  `x0 = [0; 0; 0; 0; 0; 0]`

5. Use [simulate(...)](http://drake002.csail.mit.edu/drake/doxygen/class_dynamical_system.html#a48d6cf68bc469a0217fcbb32e715414e) to run the system.  Here we simulate for 1 second:

  `[ytraj, xtraj] = r.simulate([0 1], x0)`

6. Visualize the output:

  `v.playback(xtraj)`
