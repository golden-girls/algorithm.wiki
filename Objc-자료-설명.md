### 1. 개요
Foundation이라는 Framework 안에 Collections 존재하고  Collections은 다음과 같이 분류  
(Collections : to store and iterate groups of objects or values.)  

- Basic Collections : NSArray ,NSDictionary, NSSet (NSMutableArray ,NSMutableDictionary, NSMutableSet)  
- Specialized Sets : NSCountedSet, NSOrderedSet, NSMutableOrderedSet  
- Pointer Collections : NSPointerArray, NSMapTable, NSHashTable  

### 2. NSDictionary
1)create
```objc
NSDictionary *dictionary = @{
       @"anObject" : someObject,
    @"helloString" : @"Hello, World!",
    @"magicNumber" : @42,
         @"aValue" : someValue
};
```

```objc
id objects[] = { someObject, @"Hello, World!", @42, someValue };
id keys[] = { @"anObject", @"helloString", @"magicNumber", @"aValue" };
NSUInteger count = sizeof(objects) / sizeof(id);
NSDictionary *dictionary = [NSDictionary dictionaryWithObjects:objects
                                                       forKeys:keys
                                                         count:count];
```

2) Acessing
```objc
id value = dictionary[@"helloString"];

for (NSString *key in dictionary) {
    id value = dictionary[key];
    NSLog(@"Value: %@ for key: %@", value, key);
}

```

3) Delete
```objc

NSMutableDictionary *dict = [lastMsgs mutableCopy];
[dict removeObjectsForKeys:[keys allObjects]];

```
### 3. NSMutableDictionary
1)create
```objc
NSMutableDictionary *nameTable = [[NSMutableDictionary alloc]init];
[nameTable setObject:@5 forKey:@"신"];
[nameTable setObject:@6 forKey:@"윤"];
[nameTable setObject:@4 forKey:@"서"];

```

2) Acessing
```objc
id value = dictionary[@"helloString"];

for (NSString *key in dictionary) {
    id value = dictionary[key];
    NSLog(@"Value: %@ for key: %@", value, key);
}

```

3) Delete
```objc
NSMutableDictionary *dict = [lastMsgs mutableCopy];
[dict removeObjectsForKeys:[keys allObjects]];

NSMutableDictionary *stations = [[NSMutableDictionary alloc] initWithContentsOfFile: pathToArchive];
[stations removeObjectForKey:@"KIKT"];

```
 
### 5. 예시  
**NSDictionary**
```objc
NSDictionary *homeAddressDict = @{ @"street" : @"2 Elm St.", @"city" : @"Reston" };
NSDictionary *addressesDict = @{ @"home" : homeAddressDict };
NSDictionary *contactDict = @{ @"name" : @"Jim Ray", @"addresses" : addressesDict };

NSLog(@"addressesDict : %@", addressesDict[@"home"][@"city"]);
NSLog(@"homeAddressDict: %@",homeAddressDict);
NSLog(@"addressesDict: %@",addressesDict);
NSLog(@"contactDict: %@",contactDict);
```
실행결과
```objc

//1.
addressesDict : Reston

//2.
homeAddressDict: {
    city = Reston;
    street = "2 Elm St.";
}

//3.
addressesDict: {
    home =     {
        city = Reston;
        street = "2 Elm St.";
    };
}

//4.
contactDict: {
    addresses =     {
        home =         {
            city = Reston;
            street = "2 Elm St.";
        };
    };
    name = "Jim Ray";
}
```



