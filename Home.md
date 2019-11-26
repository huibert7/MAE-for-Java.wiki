# MAE for Java
A Java GUI for applets to produce Rich Internet Applications. This project started before Sun Microsystem announced the Swing library. At the time, the only way to create applets with a GUI was to use the AWT and the results were clearly underwhelming.

I created the Macintosh Application Environment for Java as a way to build rich internet applications that could run within the browser without requiring loading massive amounts of remote classes. MAE for Java is extremely lightweight and writing apps that use this library is quite easy.

[[https://github.com/huibert7/MAE-for-Java/blob/master/Documentation/Screenshots/MAE.png|alt=MAE]]

Over the years, I wrote several apps based on MAE for Java. The most popular was a game commissioned by the Spanish DGT agency to train drivers on the changes made to the driving regulations in the mid-90's.

[[https://github.com/huibert7/MAE-for-Java/blob/master/Documentation/Screenshots/Rodando.png|alt=Rodando]]

# Writing an applet with MAE

## Defining the desktop size and the main application class

The size of the desktop is defined within the applet tag. This tag is also used to define your applet's main class, which has to extend the java.applet.Applet class.

**Example**
```
<applet codebase="Java Classes" code="MAE.class" width=402 height=267>
</applet>
```

## Setting up MAE

Your applet needs to initialize MAE within the init() method. This is also the place where the menu bar is created.

**Example**
```
public void init()
{
	setLayout(new BorderLayout());
	ApplicationThread = new Application();
	theDesktop = new Desktop(this);
	add("Center", theDesktop);

	theMenuBar = new NewMenuBar(this,theDesktop);

	/* Find the frame containing the applet. */
	Container parent = getParent();
	while (parent != null &&  !(parent instanceof Frame))
	{
  		parent = parent.getParent();
	}
	theFrame = (Frame)parent;

	ApplicationThread.Setup(this);
	ApplicationThread.start();
}
```
Resources need to be freed up once the applet is destroyed.
```
public void Destroy()
{
	int	i = 0;
	
	ApplicationThread.RunLoop = false;
	while (!ApplicationThread.RunLoop) i++;
	ApplicationThread.stop();
	ApplicationThread = null;
	theDesktop.offScreenImage.flush();
	theDesktop.offScreenImage = null;
	theDesktop.offScreenImageGC.dispose();
	theDesktop.offScreenImageGC = null;
	theDesktop = null;
}
```
## Creating the Application and setting up the menu bar

Your main application class has to extend java.util.Threat.

```
public class Application extends Thread
{
	int			Counter=1;
	MAE			theApplet;
	Desktop			theDesktop;
	NewMenuBar		theMenuBar;
	AppleFoundationClasses	AFC;
	boolean			RunLoop = true;
	
	public void Setup(MAE app)
	{
		NewMenu	 Menu1,Menu2;
	
		theDesktop = app.theDesktop;
		theMenuBar = app.theMenuBar;
		theApplet = app;
		AFC = new AppleFoundationClasses(this);

		Menu1 = new NewMenu(1,"@",false,theDesktop);
		Menu1.AddMItem("About MAE for Java...",false);
		theMenuBar.AddMenu(Menu1);

		Menu2 = new NewMenu(2,"File",false,theDesktop);
		Menu2.AddMItem("New Window",false,'N');
		theMenuBar.AddMenu(Menu2);
	}
	...
}

```

## Creating Windows

MAE includes support for both document and alert windows (which are modal). The framework works in a way that mimics MacOS 8 (Classic MacOS).

Creating alert windows is extremely easy.

## The event loop

The application logic resides within the event loop. In this loop, events (Mouse down, Key presses, etc.) are retrieved and dispatched.

**Example**

```
public void run()
{
   NewEvent		theEvent;
   FindWindowResult	theResult;
   int			i,theMenuResult,theMenu,theItem;
   long			theGrowWindowResult;
   String		text;
   Enumeration		e;
   NewWindow		Temp = null;
   NewMItem		Temp2;

   while (RunLoop) {
      theEvent = AFC.GetNextEvent((short)0xFF);
      if (theEvent != null) {
         switch (theEvent.what) {
            case (1): // mouseDown
            {
               theResult = AFC.FindWindow(theEvent.x,theEvent.y);
               switch (theResult.part) {
                  case (0): // inDesk
                  {
                     Temp = AFC.FrontWindow();
                     if (Temp != null) {
                        if (Temp.modal) AFC.SysBeep();
                     }
                     break;
                  }
                  case (1): // inMenuBar
                  {
                     Temp = AFC.FrontWindow();
                     if (Temp != null) if (Temp.modal) AFC.SysBeep();
                     else {
                        theMenuResult = theMenuBar.MenuSelect(theEvent.x,theEvent.y);
                        theMenu = theMenuResult / 65536;
                        theItem = theMenuResult & 65535;
                        switch (theMenu) {
                           case (1): // Apple Menu
                           {
                              AFC.SysBeep();
                              AFC.Alert("Written by Huibert Aalbers, huibert@informix.com", 0, 250);
                              break;
                           }
                           case (2): // Edit Menu
                           {
                              AFC.watchCursor();
                              CreateWindow(1);
                              AFC.InitCursor();
                              break;
                           }
                           case (100):	// Select Window Menu
                           {
                              i = 0;
                              e = theMenuBar.GetMenu(2).GetMItem(0).AttachedMenu.myVector.elements();
                              while (e.hasMoreElements()) {
                                 Temp2 = (NewMItem)e.nextElement();
                                 if (i==theItem) Temp2.CheckItem(true);
                                 else Temp2.CheckItem(false);
                                 i++;
                              }
                              Temp2 = (NewMItem)theMenuBar.GetMenu(2).GetMItem(0).AttachedMenu.myVector.elementAt(theItem);
                              text = Temp2.Title.text;
                              e = AFC.theWindows.elements();
                              while (e.hasMoreElements()) {
                                 Temp = (NewWindow)e.nextElement();
                                 if (text.equals(Temp.title)) break;
                              }
                              Temp.SelectWindow();
                              break;
                           }
                           case (101): {
                              switch (theItem) {
                                 case (0): // Send Behind
                                 {
                                    i = 0;
                                    e = AFC.theWindows.elements();
                                    while (e.hasMoreElements())
                                    {
                                       Temp = (NewWindow)e.nextElement();
                                       if (Temp == AFC.FrontWindow()) break;
                                       i++;
                                    }
                                    while (i>0)
                                    {
                                       i--;
                                       Temp = (NewWindow)AFC.theWindows.elementAt(i);
                                       if (Temp.visible) break;
                                    }
                                    if (i != 0) AFC.FrontWindow().SendBehind(Temp);
                                    else AFC.FrontWindow().SendBehind(null);
                                    break;
                                 }
                                 case (1): // Send Back
                                 {
                                    AFC.FrontWindow().SendBehind(null);
                                    break;
                                 }
                              }
                              break;
                           }
                           case (102):
                           {
                              switch (theItem)
                              {
                                 case (0):
                                 {
                                    AFC.FrontWindow().HideWindow();
                                    break;
                                 }
                                 case (1):
                                 {
                                    e = AFC.theWindows.elements();
                                    while (e.hasMoreElements())
                                    {
                                       Temp = (NewWindow)e.nextElement();
                                       if (!Temp.visible) Temp.ShowWindow();
                                    }
                                    break;
                                 }
                              }
                              break;
                           }
                        }
                     }
                     theMenuBar.HiliteMenu(0);
                     break;
                  }
                  case (3): // inContent
                  {
                     if (AFC.FrontWindow() != theResult.theWindow) {
                        if (!AFC.FrontWindow().modal) theResult.theWindow.SelectWindow();
                        else AFC.SysBeep();
                     }
                     else {
                        Point location = theResult.theWindow.GlobalToLocal(new Point(theEvent.x,theEvent.y));
                        FindControlResult result2 = theResult.theWindow.FindControl(location);
                        if (result2.part != 0) {
                           i = result2.theControl.TrackControl(location);
                           if (i == 11) {
                              if (result2.theControl.value == 0) result2.theControl.SetControlValue(1);
                              else result2.theControl.SetControlValue(0);
                           }
                        }
                     }
                     break;
                  }
                  case (4): // inDrag
                  {
                     theResult.theWindow.DragWindow(new Point(theEvent.x,theEvent.y));
                     break;
                  }
                  case (5): // inGrow
                  {
                     theGrowWindowResult = theResult.theWindow.GrowWindow(new Point(theEvent.x,theEvent.y),new Rectangle(60,60,500,500));
                     theResult.theWindow.SizeWindow((int)theGrowWindowResult/65536,(int)theGrowWindowResult&65535);
                     break;
                  }
                  case (6): // inGoAway
                  {
                     if (AFC.TrackGoAway(theResult.theWindow,theEvent.x,theEvent.y,theResult.part)) theResult.theWindow.CloseWindow();
                     break;
                  }
                  case (7): {
                     if (AFC.TrackBox(theResult.theWindow,theEvent.x,theEvent.y,theResult.part))
                        theResult.theWindow.ZoomWindow(theResult.part,false);
                     break;
                  }
                  case (8): {
                     if (AFC.TrackBox(theResult.theWindow,theEvent.x,theEvent.y,theResult.part))
                        theResult.theWindow.ZoomWindow(theResult.part,false);
                     break;
                  }
               }
               break;
            }
            case (2): // mouseUp
            {
               break;
            }
            case (3): // keyDown
            {
               break;
            }
            case (4): // keyUp
            {
               break;
            }
            case (5): {
               System.out.println("auto key");
               break;
            }
         }
      }
   }
		
   while (AFC.theWindows.size() > 0) {
      AFC.FrontWindow().CloseWindow();
   }
   RunLoop = true;
}
``
