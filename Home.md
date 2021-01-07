Welcome to the CPlusPlus-Physics-Environment wiki!

//Naming Scheme
/*
* Private: m_ 
* Interfaces/Controllers like py_obj, etc: control_
*/

//Outline
/*
* Modules: expose an common api regardless of library used
*	Input
*	Graphics
*	Physics
*	Timer(in simulation as well as realtime)
* 
* Composites:
*	Simple: Simulate only physics, and have a graphical representation
*	Complex: Simulate "simple", as well as logical variables such as air density, etc.
*	Independant: Allow computer generated input
*	
* Objects:
*	Simple: Exists with only physical properties
*	Complex: Must take complex properties into account each update
* 
*/


	//Generics vs Library Specifics
		//Generics only work with standard C++ data
		//Library specifics must not interact closely with engine

	//Translators
		//Take in library specifics and export C++ standards
		//Box
			//Irrlicht
				//Input and save graphics engine
				//Export setter
			//Bullet
				//Input and save physics engine
				//Export setters and getters
			//Composite
				//Holds Irrlicht and Bullet boxes
				//Update both together
				//Export setters and getters
	
	//Translator Use
		//initlize engine
		//Use template to make boxes
			//Engine provides methods to abstract to standard C++

	//Object Hierarchy
		//GFX object can only be updated 
		//Physics Engine can be set and updated
		//Complex Engine affects how gfx and physics are updated