# Minimizing Marker - Cue latencies and jitter

To reduce the timing offset between an marker and the cue hitting the subjects vision Coroutines has been used to postpone the moment when the marker gets written to the Markerstream, to the end of a frame.
[See the code](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Scripts/LSLSearchAndFindMarkerStream.cs#L77-L81) to get an idea on how this could be implemented.

# Merging Motion Capture Data and HMD Sensor Data

Regarding to a specific use case it was necessary to merge the orientation data from the head-mounted-display and the motion capture system, tracking the upper body of the subject.
See the [controller implementation](https://github.com/xfleckx/BeMoBI/blob/master/Assets/Paradigms/SearchAndFind/Scripts/PSRigidBodyForwardOnlyController.cs) for this.
the important point within this implementation is the usage of a callback provided by the OVR SDK. The following snippet shows this.

```csharp
...
         OVRCameraRigrig = FindObjectOfType<OVRCameraRig>();
         rig.UpdatedAnchors += Rig_UpdatedAnchors;
...

private void Rig_UpdatedAnchors(OVRCameraRig obj)
{
    OVRPose pose = rig.centerEyeAnchor.ToOVRPose(true);
    
    pose.orientation = Quaternion.Euler(0, -body.transform.rotation.eulerAngles.y, 0) * pose.Inverse().orientation * pose.orientation;
    
    rig.trackingSpace.FromOVRPose(pose, true);
}
```

The usage of this callback function ensures that the motion capture information are added after the hmd has reported it's information.
This is a recommendation from oculus see the [discussion on that](https://forums.oculus.com/community/discussion/30078/drift-correction-replace-the-tracker-with-mocap-data).