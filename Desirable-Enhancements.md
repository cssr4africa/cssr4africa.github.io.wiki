The following is a list of desirable enhancements to various nodes in the cssr_system ROS package. These were identified during demonstrations to test the lab tour use case.  Some enhancements will be implemented now, others once the lab tour use case has been successfully completed, during the second phase of the project in Year 3. 

### Pending Enhancements

* Update the behaviorController to use speech to announce the service that is being called.  Note that this may be problematic for services that take only a short time to complete, e.g., requesting a change in mode of operation. Some appropriate balance is needed.

* Update the behaviorController to prompt before traversing a behavior tree.

* Add a key-value pair - deicticHand LEFT | RIGHT | EITHER - to the culture knowledge base. Update behaviorController to query it and pass it to gestureExecution. Update gestureExecution to use it. Update behavior tree accordingly, if necessary.

* Implement in all nodes a means of resetting the node through a service call. This will allow a script to reset all nodes using the ROS rosservice command line interface. This will avoid having to kill all active ROS nodes and re-launch to entire system in the case of fatal failure of the system.

* Update the behaviorController to re-prompt after the initial traversal of the behaviorTree, and traverse again. This probably requires the implementation of item 5 above.

* After behaviorController issues a service request to textToSpeech in English, block (or simulate blocking behaviour) until the utterance is complete. Since the service request returns immediately, simulate this by estimating the time it takes to speak the message (e.g., assuming a fixed number of words per second, e.g., 2.5 words per second) and pausing for the time it takes to complete speaking the message.

### Completed Enhancements

* Ensure that the behaviorController does not change overtAttention to social mode after establishing mutual gaze with the visitor. This can cause the robot to fixate on faces other than that of the person with whom it has established mutual gaze, thereby appearing inattentive. 

### Abandoned Enhancements

* Modify overtAttention seek mode to adhere to cultural norms by dropping the head slightly intermittently to avoid looking at a visitor continuously for long periods. The duration of the mutual gaze before dropping the head during seeking mode is specified in the culture knowledge base using the eyeContactDuration key-value pair. <P> Reason: the initial attempt at implementing this doesn't work very well: the duration of the mutual gaze isn't long enough, and the head drop and raise movements have two jerky moved down and back up again.  It gives the impression of switching attention, rather than temporarily averting gaze.  Part of the problem is that people avert gaze not by dropping their heads, but by a saccadic movement of their eyes.  Pepper can't do this, so until the head gaze control is smooth, with minimum jerk, it is better not to implement this enhancement.
