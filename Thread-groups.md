# Thread groups
***

You have the possibility to use thread groups to manage the multithreading of a worker. You can also create your own thread group or even use the Unity thread group (if you don't want to use multi-threading possibilities).

**Normal thread group creation from a worker:**
```c#
EudiSynchronizationType synchronizationType = EudiSynchronizationType.TrueMultiThreading;
int workId = 0;

// Create the thread group...
var myThreadGroup = EudiThreading.GetThreadGroup<MyWorker>();
SetThreadShareParam(workId, myThreadGroup, synchronizationType);
```

**Unity worker group creation from a worker:**
```c#
UnityUpdateType updateType = UnityUpdateType.Update; //< Also available: FixedUpdate, LateUpdate
int groupId = 0;
int workId = 0;

// Create the unity worker group...
UnityThreadGroup myUnityGroup = new UnityThreadGroup(updateType, typeof(MyWorker), groupId);

// Create the legacy thread group...
var myThreadGroup = EudiThreading.GetThreadGroup<MyWorker>(existingGroup: myUnityGroup);
SetThreadShareParam(workId, myThreadGroup);
```

A unity worker group should always have his `groupId` and `workId` set to 0.