## A small example of typing and inheritance in JL

    class Animal {
        field name, age
        def new(name, age) {
            self.name = name
            self.age = age
        }
        
        def eq(other) {
            return self.name == other.name & self.age == other.age
        }
    }

    class Dog : Animal {
        field breed
        def new(name, age, breed) : (name, age) {
            self.breed = breed
        }
    }

    class Cat : Animal {
        field size
        def new(name, age, size) : (name, age) {
            self.size = size
        }
    }