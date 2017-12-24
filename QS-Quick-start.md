# Quick start
This short page will show how to convert your scripts easily to **Eudi**.

***

## Let's move a cube!
In this section, we are going to move a cube with the arrow keys, in both way, Unity and Eudi.  
You can find this exemple in `Exemple/E2CubeMovementWithArrows`

[Jump to Eudi way](#eudi-way)

### Standard Unity Ways
Let's look how we could make a simple cube moving with Unity.  
This is the first exemple of how we could write it:
```c#
using UnityEngine;

public class E2CubeMovementBehaviour : MonoBehaviour
{
    public float Speed = 2.0f; //< The movement speed factor
    private float m_xPos = 0.0f;

    private void Update()
    {
        if (Input.GetKey(KeyCode.LeftArrow))
            m_xPos -= Time.deltaTime * Speed;
        else if (Input.GetKey(KeyCode.RightArrow))
            m_xPos += Time.deltaTime * Speed;

        transform.position = new Vector3(m_xPos, 0, 0);
    }
}
```
Well, it seems good; but what if you have a lot of cubes, like... 1000 or 10 000? Well, first, instead of using the magical method of Unity `Update`, we could write a manager that update the class, and optimize a bit.

Second exemple:
```c#
using UnityEngine;

public class E2CubeMovementBehaviour : MonoBehaviour
{
    public float Speed = 2.0f; //< The movement speed factor
    private Vector3 m_position;

    private void Awake()
    {
        CubeMovementManager.BehavioursToUpdate.Add(this);
    }

    public void OnUpdate()
    {
        if (Input.GetKey(KeyCode.LeftArrow))
            m_position.x -= Time.deltaTime * Speed;
        else if (Input.GetKey(KeyCode.RightArrow))
            m_position.x += Time.deltaTime * Speed;

        transform.position = m_position;
    }
}
```
What changed? We renamed the fonction `Update` to `OnUpdate`, because we are going to update manually the behaviour by ourself; We also optimized a bit by removing the allocation of a new Vector3 every frame by caching it.  

Now, let's create the Manager,  
Simply create another file called `CubeMovementManager.cs`
```c#
using System.Collections.Generic;
using UnityEngine;

public class CubeMovementManager : MonoBehaviour
{
    public static List<CubeMovementBehaviour> BehavioursToUpdate = new List<CubeMovementBehaviour>();

    private void Update()
    {
        var listLength = BehavioursToUpdate.Count;
        for (int i = 0; i < BehavioursToUpdate.Count; i++)
        {
            var item = BehavioursToUpdate[i];
            item.OnUpdate();
        }
    }
}
```
Ok, when we are going to get a lot of cubes, it will cause less performance impact on Unity. But can we improve that? Yes we can, and multithreading is the best choice, so let's see how we could convert this code to the **Eudi** way!

***

### Eudi way

Ok, let's get to the interesting part!
First, let's forget how the standard way work.
Let's create four new files: `CubeMovementComponent.cs` `CubeMovementContractPosition.cs` `CubeMovementDataInput.cs` `CubeMovementWorker.cs`  
Put those new files in new folders: `Actors/CubeMovement`, and fill each files with those code:  

**CubeMovementComponent.cs**
```c#
using EudiFramework;
using UnityEngine;

public class CubeMovementComponent : EudiComponentBehaviour
{
    public CubeMovementContractPosition contractPosition;

    protected override void UnityAwake()
    {
        
    }

    protected override void UnityUpdate()
    {
        
    }
}
```

**CubeMovementContractPosition.cs**
```c#
using EudiFramework;
using UnityEngine;

public class CubeMovementContractPosition : EudiComponentContract
{
    public Vector3 Position;
}
```

**CubeMovementDataInput.cs**
```c#
public class CubeMovementDataInput
{
    public float HorizontalValue;
    public float Speed;
}
```

**CubeMovementWorker.cs**
```c#
using EudiFramework;
using EudiFramework.Threading;
using UnityEngine;

public class CubeMovementWorker : EudiComponentWorker
{
    public CubeMovementContractPosition ContractPosition;
    public CubeMovementDataInput        DataInput;

    public CubeMovementWorker(out CubeMovementContractPosition,
        ref CubeMovementDataInput dataInput)
    {

    }

    protected override void WorkerUpdate(EudiWorkerUpdateEvent ev)
    {

    }
}
```

Ok, now let's understand each classes:  
1. The main important class, the component **CubeMovementComponent** is the **Boss/View** class, it should only hold minimal logic and the contracts.  
2. The second class **CubeMovementContractPosition** is the **Contract** class, it should only hold value fields that the **Worker** send to the **Boss/View** class.  
3. The third class **CubeMovementDataInput** is the **Data** class, it should only hold value fields that the **Boss/View** send to the **Worker**.  
4. The last class and important one **CubeMovementWorker** is the **Worker** class, it will do the majority of the logic.  


***


Ok, now let's fill each class with more data.  
We are going to add the contract:  
Let's work with the worker first.  

**CubeMovementWorker.cs**
```c#
[EudiFieldContract] // You need to add this attribute for each contract
public CubeMovementContractPosition contractPosition;
public CubeMovementDataInput        DataInput;

public CubeMovementWorker(out CubeMovementContractPosition contractPosition,
        ref CubeMovementDataInput dataInput)
{
    contractPosition = ContractPosition = new CubeMovementContractPosition();
    DataInput = dataInput;
}
```
So what happened? We just added the possibility to get the new contract from the constructor and giving the Input Data.

Now the principal class:  

**CubeMovementComponent.cs**
```c#
[EudiFieldContract] // Also add the attribute here
public CubeMovementContractPosition contractPosition;

public CubeMovementDataInput DataInput = new CubeMovementDataInput();

protected override void UnityAwake()
{
    AddWorker(new CubeMovementWorker(out contractPosition, ref DataInput));
}
```

Now that the worker constructor gave us the possibility to get the contract, we can now get the contract from the component by creating a new Worker and giving it the field to fill with the new contract.  

You also need to setup the threading system of the worker, do that in the worker constructor (add those lines at the end):  

**CubeMovementWorker.cs** 
```c#
SetThreadCount(1);
SetThreadShareParam(0, EudiThreading.GetThreadGroup<CubeMovementWorker>());
```

We just added a new thread! By default, all threads are executed every **0.006 seconds** (6ms=166fps); you can modify the refresh rate by editing the variable `WorkerTask.RefreshRate` from the callback `public override OnNewWorkerTask(WorkerTask workerTask, bool firstCreation);`
The first param of `SetThreadShareParam(,)` is the workId, the second is the group (you can change the id of a group (threadId))

Now, we need to setup the second most interesting part, the cube movement!  
Add this to the worker function, **WorkerUpdate()**:

**CubeMovementWorker.cs**  
```c#
ContractPosition.Position.x = (DataInput.HorizontalValue * DataInput.Speed) * ev.WorkerTask.ReplicaTime.TimeDelta;
```

We modified the **position** field of the contract based on the **Horizontal** value of the input provided by the field **DataInput**, and to move things at the same value every second, we multiply the result by **ev.WorkerTask.ReplicaTime.TimeDelta** (There is also a class called **EudiReplicaTime** but it's not accurate for threading but reflect more **UnityEngine.Time**)

Now add this to the component function, **UnityUpdate()**:

**CubeMovementComponent.cs**
```c#
// Modify the input data...
DataInput.HorizontalValue = Input.GetAxis("Horizontal");
DataInput.Speed = Speed;
// ...

// Modify the position given by the result of the contract...
transform.position = contractPosition.Position;
```

And now, it's finished! Yes, it was a long explanation, but it was also to give some tips. You can find the final code in `Exemple/E2CubeMovementWithArrows` folder (you will have two scenes to test each method: `scene_unity` and `scene_eudi`)