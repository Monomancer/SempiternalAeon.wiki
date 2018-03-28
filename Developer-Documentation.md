Coding standards and style guides should always follow the official Unity website  
https://unity3d.college/2016/05/16/unity-coding-standards/  
and the offical C# website  
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions  
  
  
With Unity projects, it is much easier to understand the code structure if you can visualize it. So we recommend just downloading the Unity program and opening the project to see for yourself!


In general:  
-UI elements and overlays that follow the player view should be displayed in the canvas  
  (which, to those unfamiliar with unity is it's own separate entity, and anything that is placed on it is   
  displayed on the screen relative to screen size and canvas, and travels with the camera, rather than at a   
  fixed point in the world)
-Incapsulate things in larger parent objects whenever possible
    for example you'll notice that the collision detectors for the player (ground and ceiling) are both stored 
    inside of the parent object "player" along with the Main Camera. This allows us to move the player,   
    all player components, and the camera all as a single object.   
    This makes it so that making small, simple changes is easy because we don't have to realign everything every time.  
-If something is going to be used more than once, make it into a Prefab:  
    information on prefabs can be found here  https://docs.unity3d.com/Manual/Prefabs.html  
    it is relatively easy to do and can save a lot of trouble later on.   
-Check Unity first:  
   The Unity documentation is fairly extensive and easy to use. If you find yourself struggling to do something  
   relatively simple, chances are it's already been done and there is a very easy way to do it. There are many  
   built in functions that will work much better in the long run.  
   tutorials can be found here  
   https://unity3d.com/learn/tutorials  
   and the manual can be found here  
   https://docs.unity3d.com/Manual/index.html  


-Most importantly, don't panic! (if you haven't coded in Unity before, like us)  
   First starting this project was incredibly frustrating and time consuming. 
   It took one of us 5 hours to just figure out how to get a text overlay on the main camera.   
   It becomes much easier once you get past that initial shock.  
  