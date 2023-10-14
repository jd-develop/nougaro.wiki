Nougaro is an object-oriented programming language, which means you can create objects using **classes**.

*New in beta 0.15*

# Class definition

To define a class, use this syntax:
```nougaro
class Name
    
end
```

To create attributes, just use the basic `var id = value` syntax:
```nougaro
class Name
    var a = 3
    var b = 1
end
```

To create methods, just use the basic `def` syntax. Access to object’s attributes with `this`:
```nougaro
class Name
    var a = 3
    var b = 1

    def increment_b(by)
        var this.b += 1
    end

    def get_a()
        return this.a
    end
end
```

# Instanciation

To instanciate a class, just call it:
```nougaro
var instance = Name()

instance.increment_b(10)
assert instance.b == 11
```

# Inheritance

To inherit from another class, use the `class Name(Iherit)` syntax:
```nougaro
class ChildOfName(Name)
    var c = 3

    def set_c(new_value)
        var this.c = new_value
    end

    def a_plus_b_plus_c()
        return this.get_a() + this.b + this.c
    end
end
```

# Example
```nougaro
class Stack
    /* a stack is a data structure where you can add an element, pop the last element,
       read the last element, or check if it is empty. */
    var stack = []

    def is_empty() -> len(this.stack) == 0

    def push(value)
        append(this.stack, value)
    end

    def getlast() -> this.stack(-1)
    def pop_element() -> pop(this.stack)
end


def copy_stack(stack)
    # copies a stack
    var temporary = Stack()
    var copy = Stack()

    while not stack.is_empty() then
        var element = stack.pop_element()
        temporary.push(element)
    end

    while not temporary.is_empty() then
        var element = temporary.pop_element()
        copy.push(element)
        stack.push(element)
    end

    return copy
end


def destructive_print(stack)
    # prints a stack by destructing it
    while not stack.is_empty() then
        print(stack.pop_element())
    end
end


def print_stack(stack)
    # prints a stack without destructing it
    var copy = copy_stack(stack)
    destructive_print(copy)
end

```
