To create an object in PickEngine you have to create a GameObject class variable. With it you can modify the game object's parameters like position, rotation and color.


`GameObject.initialize(createObject(const char* tag_, float transform_[3], float rotation_[4], GLfloat color_[4], float vertices_[], int pointCount_, GLuint VAO_, GLuint VBO, bool textured_) `
Initializes the GameObject

`GameObject.transform(float[3]) `
Sets the position of the GameObject

`GameObject.force(float[3]) `
Adds the position of the GameObject

`GameObject.rotation(float[4]) `
Sets the rotation of the GameObject

`GameObject.rotate(float[4]) `
Adds the rotation of the GameObject

`GameObject.setColor(float[4]) `
Sets the color of the GameObject 