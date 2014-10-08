We selected energy of the body as the evaluation metric because it quantifies both the change in position and the change in orientation of a body in a single value.  The same metric is compatible with all the described experiments.  The energy metric is designed in such a way as to measure the amount of kinetic energy required to return the body to its initial configuration.
<pre><code>double energy( double mass, 
               Matrix3 inertial_tensor, 
               double dt, 
               Pose current_pose, 
               Pose desired_pose, 
               Vector3 current_linvel, 
               Vector3 desired_linvel, 
               Vector3 current_angvel, 
               Vector3 desired_angvel )
{
  // The current position of the body w.r.t. global frame
  Vector3 x = current_pose.pos;
  // The desired position of the body w.r.t. global frame
  Vector3 x_star = desired_pose.pos;
  // The current linear velocity of the body w.r.t. global frame
  Vector3 xd = current_linvel;
  // The desired linear velocity of the body w.r.t. global frame
  Vector3 xd_star = desired_linvel;
  // The current orientation of the body w.r.t. global frame
  Quaternion q = current_pose.rot;
  // The desired orientation of the body w.r.t. global frame
  Quaternion q_star = desired_pose.rot;
  // The current angular velocity of the body w.r.t. global frame
  Vector3 thetad = current_angvel;
  // The desired angular velocity of the body w.r.t. global frame
  Vector3 thetad_star = desired_angvel;
  // The inertial tensor of the body w.r.t. global frame
  Matrix3 I = inertial_tensor;

  // The current rate of change in orientation w.r.t. to desired orientation
  Quaternion qd = (q_star - q) * (1.0 / dt);

  // The linear velocity of the body w.r.t. the desired position and the desired linear velocity
  Vector3 v = (x_star - x) / dt + (xd_star - xd);

  // The angular velocity of the body w.r.t. the desired orientation and desired angular velocity
  Vector3 omega = to_omega( q, qd ) + (thetad_star - thetad);

  // energy =    1/2 * m * v^T * v      +  1/2 * omega^T * I * omega
  //              linear component      +      angular component
  double KE = (0.5 * v.Dot( v ) * mass) + (0.5 * omega.Dot( I * omega ));

  return KE;
}
</code></pre>

The function <code>to_omega</code> converts a Quaternion based change in orientation to a 3-tuple vector derivative.

<pre><code>Vector3 to_omega( Quaternion q, Quaternion qd ) {
  Vector3 omega;
  omega.x = 2 * (-q.x * qd.w + q.w * qd.x - q.z * qd.y + q.y * qd.z);
  omega.y = 2 * (-q.y * qd.w + q.z * qd.x + q.w * qd.y - q.x * qd.z);
  omega.z = 2 * (-q.z * qd.w - q.y * qd.x + q.x * qd.y + q.w * qd.z);
  return omega;
}
</code></pre>

The desired position, desired linear velocity, desired orientation, and desired angular velocity of the body is the position, linear velocity, orientation, and angular velocity respectively of the body with respect to either the left or right gripper in the initial configuration.  Each iteration, the current energy is computed again using the body's updated position, linear velocity, orientation, and angular velocity with respect to both the left and right grippers.  The two energies, w.r.t. the left gripper and w.r.t. the right gripper then are averaged to compute a single energy value for the body.