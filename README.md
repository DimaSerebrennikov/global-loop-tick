# Global loop tick

The technology allows any class to use the UnityEngine.Object.Update function, as well as similar functions, via static state, which can be unloaded using the Loop.Refresh method. This implementation uses only one MonoBehavior, so performance will be higher than using multiple built-in Update methods.