## DAY1:

### variables, constants

```swift
var name = "Mike"
name = "Tom"
```

```swift
let color = "blue"
```

### strings

```swift
let actor = "Denzel Washington"
let filename = "paris.jpg"
let result = "⭐️ You win! ⭐️"
```

Multi-line strings

```swift
let movie = """
A day in
the life of an
Apple engineer
"""
```

some functionality of string

 read the ==length of a string== by writing `.count` 

```swift
print(actor.count)
```

Because `actor` has the text “Denzel Washington”, that will print 17 

The second useful piece of functionality is `uppercased()`, which ==sends back the same string except every one of its letter is uppercased==:

```swift
print(result.uppercased())
```

"⭐️ YOU WIN! ⭐️"

The last piece of helpful string functionality is called `hasPrefix()`, and lets us know ==whether a string starts with some letters== of our choosing:

```swift
print(movie.hasPrefix("A day"))
```

There’s also a `hasSuffix()` counterpart, which checks ==whether a string ends with some text:==

```swift
print(filename.hasSuffix(".jpg"))
```

### numbers

```swift
let score = 10
```

```swift
let reallyBig = 100000000
```

```swift
let reallyBig = 100_000_000
```

Swift doesn’t actually care about the underscores, so if you wanted you could write this instead:

```swift
let reallyBig = 1_00__00___00____00
```

Of course, you can also create integers from other integers, using the kinds of arithmetic operators that you learned at school: `+` for addition, `-` for subtraction, `*` for multiplication, and `/` for division.

For example:

```swift
let lowerScore = score - 2
let higherScore = score + 10
let doubledScore = score * 2
let squaredScore = score * score
let halvedScore = score / 2
print(score)
```

```swift
counter += 5
print(counter)
counter *= 2
print(counter)
counter -= 10
print(counter)
counter /= 2
print(counter)
```

integers have some useful functionality attached. For example, you can call `isMultiple(of:)` on an integer ==to find out whether it’s a multiple of another integer==.

So, we could ask whether 120 is a multiple of three like this:

```swift
let number = 120
print(number.isMultiple(of: 3))
```

True

## DAY2

### booleans

```swift
var gameOver = false
print(gameOver)

gameOver.toggle()
print(gameOver)
```

That will print false first, then after calling ==toggle( )== will print true. Yes, that’s ==the same as using `!`== just in slightly less code, but it’s surprisingly useful when you’re dealing with complex code!

### string interpolation

For example, we could create one string constant and one integer constant, then combine them into a new string:

```swift
let name = "Taylor"
let age = 26
let message = "Hello, my name is \(name) and I'm \(age) years old."
print(message)
```

String interpolation is much more efficient than using `+` to join strings one by one, but there’s another important benefit too: you can pull in integers, decimals, and more with no extra work.

## DAY3

### array

Let’s start with some simple examples of creating arrays:

```swift
var beatles = ["John", "Paul", "George", "Ringo"]
let numbers = [4, 8, 15, 16, 23, 42]
var temperatures = [25.3, 28.2, 26.4]
```

If your array is variable, you can modify it after creating it. For example, you can use `append()` to add new items:

```swift
beatles.append("Adrian")
```

However, Swift does watch the *kind* of data you’re trying to add, and will make sure your array only ever contains one type of data at a time. So, this kind of code [isn’t allowed](https://twitter.com/MuseumShuffle/status/1444267345103532032?s=20):

```swift
temperatures.append("Chris")
```

You can see this more clearly when you want to start with an empty array and add items to it one by one. This is done with very precise syntax:

```swift
var scores = Array<Int>()
scores.append(100)
scores.append(80)
scores.append(85)
print(scores[1])
```

You can make other kinds of array by specializing it in different ways, like this:

```swift
var albums = Array<String>()
albums.append("Folklore")
albums.append("Fearless")
albums.append("Red")
```

Arrays are so common in Swift that there’s a special way to create them: rather than writing `Array<String>`, you can instead write `[String]`. So, this kind of code is exactly the same as before:

```swift
var albums = [String]()
albums.append("Folklore")
albums.append("Fearless")
albums.append("Red")
```

Swift’s type safety means that it must always know what type of data an array is storing. That might mean being explicit by saying `albums` is an `Array<String>`, but if you provide some initial values Swift can figure it out for itself:

```swift
var albums = ["Folklore"]
albums.append("Fearless")
albums.append("Red")
```

First, you can use ==.count== to read how many items are in an array, just like you did with strings:

```swift
print(albums.count)
```

Second, you can remove items from an array by using either ==remove(at: )==to remove one item at a specific index, or `removeAll()` to remove everything:

```swift
var characters = ["Lana", "Pam", "Ray", "Sterling"]
print(characters.count)

characters.remove(at: 2)
print(characters.count)

characters.removeAll()
print(characters.count)
```

That will print 4, then 3, then 0 as characters are removed.

Third, you can check whether an array contains a particular item by using ==contains( )==, like this:

```swift
let bondMovies = ["Casino Royale", "Spectre", "No Time To Die"]
print(bondMovies.contains("Frozen"))
```

Fourth, you can sort an array using ==sorted( )==, like this:

```swift
let cities = ["London", "Tokyo", "Rome", "Budapest"]
print(cities.sorted())
```

Finally, you can reverse an array by calling `reversed()` on it:

```swift
let presidents = ["Bush", "Obama", "Trump", "Biden"]
let reversedPresidents = presidents.reversed()
print(reversedPresidents)
```

**Tip:** When you reverse an array, Swift is very clever – it doesn’t actually do the work of rearranging all the items, but instead just remembers to itself that you want the items to be reversed. So, when you print out `reversedPresidents`, don’t be surprised to see it’s not just a simple array any more!

### dictionary

```swift
let employee2 = ["name": "Taylor Swift", "job": "Singer", "location": "Nashville"]
```

When it comes to reading data out from the dictionary, you use the same keys you used when creating it:

```swift
print(employee2["name"])
print(employee2["job"])
print(employee2["location"])
```

If you try that in a playground, ==you’ll see Xcode throws up various warnings along the lines of “Expression implicitly coerced from 'String?' to 'Any’”.== Worse, if you look at the output from your playground you’ll see it prints ==`Optional("Taylor Swift")` rather than just `Taylor Swift== – what gives?

 Swift provides an alternative: when you access data inside a dictionary, it will tell us “you might get a value back, but you might get back nothing at all.” Swift calls these *optionals* because the existence of data is optional - it might be there or it might not.

when reading from a dictionary, you can provide a *default* value to use if the key doesn’t exist.

Here’s how that looks:

```swift
print(employee2["name", default: "Unknown"])
print(employee2["job", default: "Unknown"])
print(employee2["location", default: "Unknown"])
```

Or we could track years when Olympics took place along with their locations:

```swift
let olympics = [
    2012: "London",
    2016: "Rio de Janeiro",
    2021: "Tokyo"
]

print(olympics[2012, default: "Unknown"])
```

You can also create an empty dictionary using whatever explicit types you want to store, then set keys one by one:

```swift
var heights = [String: Int]()
heights["Yao Ming"] = 229
heights["Shaquille O'Neal"] = 216
heights["LeBron James"] = 206
```

Finally, just like arrays and the other data types we’ve seen so far, dictionaries come with some useful functionality that you’ll want to use in the future – `count` and `removeAll()` both exists for dictionaries, and work just like they do for arrays.

### set

First, here’s how you would make a set of actor names:

```swift
let people = Set(["Denzel Washington", "Tom Cruise", "Nicolas Cage", "Samuel L Jackson"])
```

 Remember, the set will automatically ==remove any duplicate values,==and it won’t remember the exact order that was used in the array.

The second important difference when adding items to a set is visible when you add items individually. Here’s the code:

```swift
var people = Set<String>()
people.insert("Denzel Washington")
people.insert("Tom Cruise")
people.insert("Nicolas Cage")
people.insert("Samuel L Jackson")
```

Notice how we’re using `insert()`? When we had an array of strings, we added items by calling `append()`, but that name doesn’t make sense here – we aren’t adding an item to the end of the set, because the set will store the items in whatever order it wants.

Instead of storing your items in the exact order you specify, ==sets instead store them in a highly optimized order that makes it very fast to locate items==. And the difference isn’t small: if you have an array of 1000 movie names and use something like `contains()` to check whether it contains “The Dark Knight” Swift needs to go through every item until it finds one that matches – that might mean checking all 1000 movie names before returning false, because The Dark Knight wasn’t in the array.

**Tip:** Alongside `contains()`, you’ll also find `count` to read the number of items in a set, and `sorted()`to return a sorted array containing the the set’s items.

### enum

we could rewrite our weekdays into a new enum like this:

```swift
enum Weekday {
    case monday
    case tuesday
    case wednesday
    case thursday
    case friday
}
```

That calls the new enum `Weekday`, and provides five cases to handle the five weekdays.

Now rather than using strings, we would use the enum. Try this in your playground:

```swift
var day = Weekday.monday
day = Weekday.tuesday
day = Weekday.friday
```

Swift does two things that make enums a little easier to use. First, when you have many cases in an enum ==you can just write `case` once==, then separate each case with a comma:

```swift
enum Weekday {
    case monday, tuesday, wednesday, thursday, friday
}
```

Second, remember that once you assign a value to a variable or constant, its data type becomes fixed – you can’t set a variable to a string at first, then an integer later on. Well, for enums this means you can skip the enum name after the first assignment, like this:

```swift
var day = Weekday.monday
day = .tuesday
day = .friday
```

Swift knows that `.tuesday` must refer to `Weekday.tuesday` because `day` must always be some kind of `Weekday`.

Although it isn’t visible here, one major benefit of enums is that Swift stores them in an optimized form – when we say `Weekday.monday` Swift is likely to store that using a single integer such as 0, which is much more efficient to store and check than the letters M, o, n, d, a, y.

## DAY4

### type annotations

Swift is able to figure out what type of data a constant or variable holds based on what we assign to it. However, sometimes we don’t want to assign a value immediately, or sometimes we want to override Swift’s choice of type, and that’s where type annotations come in.

```swift
let surname: String = "Lasso"
var score: Int = 0
var albums: [String] = ["Red", "Fearless"]
var user: [String: String] = ["id": "@twostraws"]
var books: Set<String> = Set(["The Bluest Eye", "Foundation", "Girl, Woman, Other"])
```

```swift
var soda: [String] = ["Coke", "Pepsi", "Irn-Bru"]
```

Type annotation isn’t needed there, because Swift can see you’re assigning an array of strings. However, if you wanted to create an *empty* array of strings, you’d need to know the type:

```swift
var teams: [String] = [String]()
```

Some people prefer to use type annotation, then assign an empty array to it like this:

```swift
var cities: [String] = []
```

I prefer to use type inference as much as possible, so I’d write this:

```swift
var clues = [String]()
```

Values of an enum have the same type as the enum itself, so we could write something like this:

```swift
enum UIStyle {
    case light, dark, system
}

var style = UIStyle.light
style = .dark
```

The most common exception to this is with constants I don’t have a value for yet. You see, Swift is really clever: you can create a constant that doesn’t have a value just yet, later on *provide* that value, and Swift will ensure we don’t accidentally use it until a value is present. It will also ensure that you only ever set the value once, so that it remains constant.

For example:

```swift
let username: String
// lots of complex logic
username = "@twostraws"
// lots more complex logic
print(username)
```

That code is legal: we’re saying `username` will contain a string at some point, and we provide a value before using it. If the assignment line – `username = "@twostraws"` – was missing, then Swift would refuse to build our code because `username` wouldn’t have a value, and similarly if we tried to set a value to `username` a second time Swift would also complain. 

## DAY5

### if

```swift
let speed = 88
let percentage = 85
let age = 18

if speed >= 88 {
    print("Where we're going we don't need roads.")
}

if percentage < 85 {
    print("Sorry, you failed the test.")
}

if age >= 18 {
    print("You're eligible to vote")
}
```

```swift
let userAge = 14
let hasParentalConsent = true

if userAge >= 18 || hasParentalConsent == true {
    print("You can buy the game")
}
```

```swift
enum TransportOption {
    case airplane, helicopter, bicycle, car, scooter
}

let transport = TransportOption.airplane

if transport == .airplane || transport == .helicopter {
    print("Let's fly!")
} else if transport == .bicycle {
    print("I hope there's a bike path…")
} else if transport == .car {
    print("Time to get stuck in traffic.")
} else {
    print("I'm going to hire a scooter now!")
}
```

### switch

```swift
let day = 5
print("My true love gave to me…")

switch day {
case 5:
    print("5 golden rings")
case 4:
    print("4 calling birds")
case 3:
    print("3 French hens")
case 2:
    print("2 turtle doves")
default:
    print("A partridge in a pear tree")
}
```

That will print “5 golden rings”, which isn’t quite right. On day 1 only “A partridge in a pear tree” should be printed, on day 2 it should be “2 turtle doves” *then* “A partridge in a pear tree”, on day 3 it should be “3 French hens”, “2 turtle doves”, and… well, you get the idea.

We can use `fallthrough` to get exactly that behavior:

```swift
let day = 5
print("My true love gave to me…")

switch day {
case 5:
    print("5 golden rings")
    fallthrough
case 4:
    print("4 calling birds")
    fallthrough
case 3:
    print("3 French hens")
    fallthrough
case 2:
    print("2 turtle doves")
    fallthrough
default:
    print("A partridge in a pear tree")
}
```

That will match the first case and print “5 golden rings”, but the `fallthrough` line means `case 4` will execute and print “4 calling birds”, which in turn uses `fallthrough` again so that “3 French hens” is printed, and so on. It’s not a perfect match to the song, but at least you can see the functionality in action!

### ernary conditional operator

```swift
let age = 18
let canVote = age >= 18 ? "Yes" : "No"
```

```swift
let names = ["Jayne", "Kaylee", "Mal"]   
let crewCount = names.isEmpty ? "No one" : "\(names.count) people"
print(crewCount)
```

```swift
enum Theme {
    case light, dark
}

let theme = Theme.dark

let background = theme == .dark ? "black" : "white"
print(background)
```