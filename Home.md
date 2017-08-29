```````Turtle-Mock-Create```````
```````This script make c++ turtle mock from class interface.```````

```````Input interface file should be as the following form:```````
````````class IShape````````
````````{````````
````````public:````````
  ````````virtual double GetPerimeter() const = 0;````````
  ````````virtual double GetArea() const = 0;````````
  ````````virtual void SetName(const std::string& name) = 0;````````
  ````````virtual int GetNumberOfVertices() const = 0;````````
````````}````````

```````output file:```````
````````#include "IShape.h"````````
````````MOCK_BASE_CLASS(MockShape, IShape)````````
````````{````````
        ````````MOCK_CONST_METHOD(GetPerimeter, 0, double());````````
        ````````MOCK_CONST_METHOD(GetArea, 0, double());````````
        ````````MOCK_NON_CONST_METHOD(SetName, 1, void(const std::string& name));````````
        ````````MOCK_CONST_METHOD(GetNumberOfVertices, 0, int());````````
````````};````````
