Here is a cool video showing a nutating wedding ring, and starring professor Peter Fisher.
[[http://www.youtube.com/watch?v=8TIQ0m01LCo]]
[[http://i.imgur.com/OGxYi.png]]

##Level 0

Let's try to analyze quickly the dynamics of such a wobbly ring (I'm particularly interested in the motion at the end when the ring starts wobbling)
Question 1: Given the angle of inclination of the ring with the table is \( \theta \), 
the radius  that the contact point traces out on the table is R, and the ring size is r, 
what is the rotation rate of the ring?

Rigid body motion can be terribly complicated, but we know that 

\[ \tau_{CM} = \frac{dL_{CM}}{ dt} \]
is always true.

Hence we will try to compute everything about the center of mass, and see what happens.

Call \( \Omega \hat{z} \) the angular velocity of the point of contact of the ring with the table with respect to the center
of the circle traced by that table, in the frame of the table.
Switch into the frame that rotates at \( \Omega \hat{z} \) centered at the center of mass.
In that frame, the axis of the ring is stationary, and all it does is spin.  In particular, it has to spin at \( \Omega \frac{R}{r} \)
to not slip.  The spin angular velocity points along one of the principal axis of the ring, in the negative direction.
We will call \( \hat{s} \), the spin unit vector axis.

By additiona of angular velocity between frames, the total angular velocity of the ring in the rest frame of the table is,
the sum of the angular velocity from table to the frame rotating at \( \Omega \hat{z}\) and the spin velocity in that frame:

\[ \omega = \Omega \hat{z} - \hat{s} \frac{\Omega R}{r}=
 \Omega \left( \hat{s'} \sin(\theta) + \hat{s} (\cos(\theta) - \frac{R}{r})\right) \]

where s' is the axis perpendicular to the spin axis.

The moment of inertia tensor of the ring about its principle axis is:

$$
\left(\begin{matrix}
I_{s}&0&0 \\\\
0&I&0 \\\\
0&0&I \end{matrix} \right)
$$


Where \(I_s\) is the moment about the spin axis, and I are the moment about the perpendicular axis to the spin axis

\[I_s = Mr^2
\]
\[ I = \frac{Mr^2}{2}\]

We can now compute the angular momentum vector:

\[ L = I \omega = I_s \Omega (\cos(\theta)- \frac{R}{r}) \hat{s} + I \Omega \sin(\theta) \hat{s'} \]

Chug into euler's equations of motion:
\[ \frac{d L_{CM}}{dt} =  \sum \tau_{CM} = \frac{\partial L}{\partial t}|_{about principle axis} + \omega_{CM} \times L_{CM}\]

The first terms is 0, while the second gives:

\[(\hat{s} \times \hat{s'}) \left(  I_s(\cos{\theta} - \frac{R}{r})- I \cos \theta \right) \]


How about the total torque?
  If we take torque about the center of mass, there are torques acting:
- Torque due to normal force, of magnitude mgr\( \cos \theta \)
- Torque due to friction, acting inward, and allowing the center of mass of the ring to trace out a circle
or radius \(R- r \cos(\theta)\), hence of magnitude: 
\[ m \Omega ^2 r (R- r \cos(\theta)) \sin \theta \]

The total torque about center of mass is:

\[(\hat{s} \times \hat{s'}) \left(m \Omega ^2 r(R- r \cos(\theta)) \sin \theta- mgr \cos \theta \right)\]

Equating the two expressions lead us to a nutation rate of:


\[ \Omega = \sqrt{\frac{mgr\cos\theta }{ I \cos \theta+ I_s (R/r - \cos \theta) + mr(R - r \cos \theta) }} \]

Using the specific value of the moments of inertia,

\[ \Omega = 2\sqrt{\frac{g \cos \theta}{r(6 \frac{R}{r}- 5 \cos \theta)}} \]

### Some more questions to explore

1.  Is there a critical angular velocity of rotation at which the motion is stable with respect to perturbations
2.  How do you model the dissipative effect? (maybe, there is a surface of contact between the ring and the table that is 
not just a point)

### Critical Angular Velocity.

Initially the ring spins REALLY fast and its spin axis is approximately vertical, and its center of mass stationary.
Let us suppose as it slows down, the center of mass moves along a vertical axis, i. e., the center of mass does not move sideways.

Let us analyze the transition between vertical spinning, and wobbling. When the ring starts to wobble, to a good
approximation, the center of mass moves only vertically.  Let the tilt angle be \(\theta \) at the beginning of 
wobbling.  We note the point of contact with the ground traces a small
circle of radius \(R \sin \theta \).  The angular rate at which that circle is traced is called \( \Omega \)
The angular velocity of the ring about its instantaneous center of rotation (the point of contact) can be calculated as follows:

1. Go to the frame that rotates about the z axis at \(\Omega \hat{z}\)
In that frame, the ring only spins about its center, at a rate \(-\Omega \sin \theta \hat{s}\) which
we remind the read that \(\hat{s}\) is the unit vector pointing about the spin axis of the ring.

2. The total angular velocity about the lab frame is the sum of those two velocities:
\[ \omega = \Omega \hat{z} - \Omega \sin \theta \hat{s} = \Omega \cos \theta \hat{s'}
\]
where \(\hat{s'}\) is the unit vector that joins the point of contact with the ground and the center of the ring.

### Sketchy derivation

Write a torque equation for small perturbations around the instantaneous center of rotation (ICR) is:

\[\frac{dL}{dt} = \tau \]

\[L = I \omega = I_s \Omega \cos \theta \hat{s}\]

Assuming steady state rotation (\(\dot{\Omega} = 0 \))

\[\rightarrow  \frac{dL}{dt} = I_s \Omega \cos \theta  \Omega \sin \theta (\hat{s} \times \hat{s'})  = mg r \sin \theta \]

where \(I_s = \frac12 m r^2 \)

There's two solutions in general, but they match,
when 
\[ \Omega = \Omega_{c} = \sqrt{\frac{2g}{r}}\]
Note that dimensional analysis would have gotten us off by a factor of \(\sqrt{2}\)

### Less sketchy derivation

We note we can make the construction less questionable by using effective potentials:
i.e. move to the rotating frame and add centrifugal potentials, and 
calculate \(\frac{d^2 V_e}{d\theta^2}|_{\theta = 0}\) to assess the stability