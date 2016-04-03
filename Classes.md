## A small example of typing and inheritance in JL

    class Animal {
        field name, age, say_msg
        def new(name, age, say_msg) {
            self.name = name
            self.age = age
            self.say_msg = say_msg
        }
        
        def speak(other) print_strln(self.say_msg)
    }

    class Dog : Animal {
        field breed
        def new(name, age, breed) : (name, age, 'Woooff!')
            self.breed = breed
    }

    class Cat : Animal {
        field size
        def new(name, age, size) : (name, age, 'Meoooww!')
            self.size = size
    }

    def test_is(obj, cls)
        print_strln(if obj is cls 'Success' else 'Failure')

    def test_isnt(obj, cls)
        print_strln(if obj isnt cls 'Success' else 'Failure')
    
    def main {
        dog1 = Dog.new('dog1', 4, 'Daschund')
        cat1 = Cat.new('cat1', 1, 3)
        
        dog1.speak()
        cat1.speak()
        
        test_is(dog1, Dog)
        test_is(dog1, Animal)
        
        test_is(cat1, Cat)
        test_is(cat1, Animal)
        
        test_isnt(dog1, Cat)
        test_isnt(cat1, Dog)
    }

## Output
    Woooff!
    Meoooww!
    Success
    Success
    Success
    Success
    Success
    Success
