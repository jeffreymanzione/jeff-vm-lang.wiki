## Collect Example
    import lib.src.default.array
    import lib.src.default.print

    class Person {
        field name, age
        def new(name, age) {
            self.name = name
            self.age = age
        }
    }

    def main {
        candidates = [Person('Jeb', 63), Person('Hillary', 68), Person('Donald', 69), 
                      Person('Ted', 45), Person('Marco', 44), Person('Bernie', 74)]
                      
        oldest   = collect(candidates, @(a,b){if a.age > b.age then a else b})
        youngest = collect(candidates, @(a,b){if a.age > b.age then b else a})
        
        print_strsln(['Oldest candidate is ', oldest.name, '.'])
        print_strsln(['Youngest candidate is ', youngest.name, '.'])
    }

## Output
    Oldest candidate is Bernie.
    Youngest candidate is Marco.