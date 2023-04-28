This will hopefully not be the last time Kimble will be used this way. I say that because the potential for this robot and its idea is extremely high. The code as of right now is all proof-of-concept, however, with more research and work done to it, I believe it can do great things.

# Computer Vision Model
This will _need_ to be updated. With any ML model, over time the performance will degrade. You need to retrain it. Preferably, add _more_ images, as well as choose a better model. Look at the latest computer vision models and try to create algorithm for Kimble. Think of this as Kimble's optometrist appointment :)

# Path Finding
Right now, it should only be looking for outlets running along a wall. Try out RGBD-SLAM (RGB-depth simultaneous localization and mapping) with Kimble. The camera (RealSense) has RGB and depth-perception capabilities. This can be used to create a SLAM algorithm that will not rely on ultrasonic sensors.

# Battery Charging
The original concept was to have Kimble plug itself in when it was low on battery. As the default way Kimble came to Goucher, there is no way for it to 'plug itself in'. It can hold a plug, and plug itself in theoretically. However, its battery does not work like that. If you can Jerry-rig a way for the robot to be plug-able--have Kimble detect its won voltage level and at a certain threshold, make it plug itself in. 