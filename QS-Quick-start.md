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
}
```