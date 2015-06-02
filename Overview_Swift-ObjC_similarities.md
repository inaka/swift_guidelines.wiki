### Doing the things you normally do in Objective-C the Swift way

Thanks to the **awesome** (*cough cough*) code completion in **Xcode**, in most cases you'll know how to most things you need to do. There are, however, sometimes different ways of accomplishing things you need to do.

#### Categories and Extensions
##### Objective-C: Categories
Adding functionality to existing classes (either your own, or classes belonging to an existing framework) in Objective-C is done by creating a **category**.

`Person+Extras.h`

    @interface Person (Extras)
    - (NSString *)fullName;
    @end

`Person+Extras.m`

    @implementation Person (Extras)
    - (NSString *)fullName {
        return [NSString stringWithFormat:@"%@ %@", self.firstName, self.lastName];
    }
    @end

##### Swift: Extensions
Adding functionality to existing classes or structs (either your own, or those belonging to an existing framework) in Swift is done by creating an **extension**.

`PersonExtension.swift`

    extension Person {
        func fullName() -> String {
            return "\(self.firstName) \(self.lastName)"
        }
    }

Note that in both Objective-C and Swift, these need not be in a separate file, but for extensive changes, should be.

#### Equality <a name="equality">equality</a>
##### Objective-C