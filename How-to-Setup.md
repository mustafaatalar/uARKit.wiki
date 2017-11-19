1. Create your Xcode Project

2. Move the folder uARKit into your project

![](https://raw.githubusercontent.com/mustafaatalar/wiki-files/master/uarkit/howto4.png)

3. Create a ViewController and inherit it from uARView2DController 

![](https://raw.githubusercontent.com/mustafaatalar/wiki-files/master/uarkit/howto1.png)

4. Set custom class as uARView2D for the View in ViewController

![](https://raw.githubusercontent.com/mustafaatalar/wiki-files/master/uarkit/howto2.png)
![](https://raw.githubusercontent.com/mustafaatalar/wiki-files/master/uarkit/howto3.png)

5. You will have an object instance named 'world2D' in ViewController. You can call the methods belong to uARWorld2D class described in [API References](https://github.com/mustafaatalar/uARKit/wiki/API-References---uARWorld2D) page. At first you can set the global parameters:

        override func viewDidLoad() {

        super.viewDidLoad()

        world2D.setCoordinateMode(mode: .compass)

        world2D.setLigtingFactor(factor: 1)

        }

