This tutorial covers how to add a controller to a system that you are simulating.  I'm assuming you have a system from [Simulating a URDF](https://github.com/andybarry/flight/wiki/Tutorial:-Simulating-a-URDF) or [Simulating Floating Base Systems](https://github.com/andybarry/flight/wiki/Tutorial:-Simulating-Floating-Base-Systems) that you have modified to take control inputs.

1. Create a [ConstantTrajectory](http://drake002.csail.mit.edu/drake/doxygen/class_constant_trajectory.html#ae9f5248af21544da5e74fb6bbca83171) for your control input:

   ````
   constant_traj = ConstantTrajectory([.5 -.5 0]); % here I have three inputs, .5, -.5, and 0
   ````

2. Set the output frame of the ConstantTrajectory to be the input frame of the RigidBodyManipulator:
    ````
    constant_traj = constant_traj.setOutputFrame(r.getInputFrame());
    ````

3. [Cascade](http://drake002.csail.mit.edu/drake/doxygen/class_drake_system.html#a250078a47f9beda3e5ca21320cd778a8) the systems together, making the output of the constant trajectory the input of the RigidBodyManipulator:
    ````
    feedback_system = cascade(constant_traj, r);
    ````

4. Simulate the system:
    ````
    [ytraj, xtraj] = feedback_system.simulate([0 1], x0);
    
    v.playback(xtraj)
    ````

5. Our full code:
    ````
    options.floating = true;
    r = RigidBodyManipulator('urdf/robots/TBSC_assembly_urdf2.URDF', options);
    v = r.constructVisualizer;

    x0 = [0; 0; 0; 0; 0; 0; 10; 0; 0; 0; 0; 0];

    constant_traj = ConstantTrajectory([.5 -.5 0]); % here I have three inputs, .5, -.5, and 0
    constant_traj = constant_traj.setOutputFrame(r.getInputFrame());

    feedback_system = cascade(constant_traj, r);

    [ytraj, xtraj] = feedback_system.simulate([0 1], x0);

    v.playback(xtraj)
    ````
