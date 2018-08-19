### Filters

EasyRpc provides the ability to apply filters to your rpc calls by implementing one or both of the interfaces `ICallExecuteFilter` and `ICallExceptionFilter`.

```C#
app.UseJsonRpc("", api => 
{
   api.ApplyFilter<CustomFilter>();
   api.Expose<IntMathService>();
});

public class CustomFilter : ICallExecuteFilter, ICallExceptionFilter
{
   public void AfterExecute(ICallExecutionContext context)
   {
   }

   public void BeforeExecute(ICallExecutionContext context)
   {
   }

   public void HandleException(ICallExecutionContext context, Exception exception)
   {
   }   
}
``` 