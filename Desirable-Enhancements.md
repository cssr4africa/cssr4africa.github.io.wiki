The following is a list of desirable enhancements to various nodes in the cssr_system ROS package. These were identified during demonstrations to test the lab tour use case.  Some enhancements will be implemented now, others once the lab tour use case has been successfully completed, during the second phase of the project in Year 3. 

### Pending Enhancements

* Add a key-value pair - deicticHand LEFT | RIGHT | EITHER - to the culture knowledge base. Update behaviorController to query it and pass it to gestureExecution. Update gestureExecution to use it. Update behavior tree accordingly, if necessary.

* Implement in all nodes a means of resetting the node through a service call. This will allow a script to reset all nodes using the ROS rosservice command line interface. This will avoid having to kill all active ROS nodes and re-launch to entire system in the case of fatal failure of the system.

* After behaviorController issues a service request to textToSpeech in English, block (or simulate blocking behaviour) until the utterance is complete. Since the service request returns immediately, simulate this by estimating the time it takes to speak the message (e.g., assuming a fixed number of words per second, e.g., 2.5 words per second) and pausing for the time it takes to complete speaking the message.

### Completed Enhancements

- The behaviorController has been updated to provide the following functionality.

   - overtAttention no longer changes to social mode after establishing mutual gaze with the visitor. This can cause the robot to fixate on faces other than that of the person with whom it has established mutual gaze, thereby appearing inattentive. 

* The behaviorController now uses speech to announce the service that is being called.  Note that this may be problematic for services that take only a short time to complete, e.g., requesting a change in mode of operation. Some appropriate balance is needed.

* The behaviorController now prompts before traversing a behavior tree.

* The behaviorController now re-prompts after the initial traversal of the behaviorTree, and traverse again.  

* The behaviorController unit tests now support testing different execution paths within the mission specification (behavior tree). A new configuration file key enables selection among four partial paths and a complete path.

* The behaviorController Requests to the TextToSpeech service now include blocking behavior for a duration proportional to the number of words, ensuring that utterances are completed before the next step proceeds.

* The behaviorController now allows for the enunciation of the name of each action and condition node as it is being traversed during execution. The option is provided as a configuration key.

* Modify overtAttention seek mode to adhere to cultural norms by dropping the head slightly intermittently to avoid looking at a visitor continuously for long periods. The duration of the mutual gaze before dropping the head during seeking mode is specified in the culture knowledge base using the eyeContactDuration key-value pair.  
