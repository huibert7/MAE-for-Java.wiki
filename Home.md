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