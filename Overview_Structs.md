### Structs are **Value Types**

    struct TutorialStruct {
        var firstVariable : Int

        init(firstVariable : Int) {
            self.firstVariable = firstVariable
        }

        mutating func changeFirstVariable(newVal : Int) {
            self.firstVariable = newVal
        }
    }

    func ==(lhs: TutorialStruct, rhs: TutorialStruct) -> Bool {
        return lhs.firstVariable == rhs.firstVariable
    }

When copying a struct, the copy is just that: a *copy*.

    var structTest = TutorialStruct(firstVariable: 0)
    var secondStructTest = structTest
    println(structTest.firstVariable) // 0
    println(secondStructTest.firstVariable) // 0

    secondStructTest.firstVariable = 2
    println(structTest.firstVariable) // 0
    println(secondStructTest.firstVariable) // 2

because `secondStructTest` was declared using `var` instead of `let`, `firstVariable` can be changed. 
