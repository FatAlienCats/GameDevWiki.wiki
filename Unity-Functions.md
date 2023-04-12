# IEnumerator
IEnumerator functions allow you to implement systems that run outside of the Update per frame system. They are very used for timers and delaying changes in the game. You need a yeild return new for it to work. 

In the code you call it with:  
```StartCoroutine(FunctionName(1));```

```csharp
IEnumerator FunctionName(float sec)
    {
        // Add content before wait
        yield return new WaitForSeconds(sec);
        // Add content after wait
    }
```