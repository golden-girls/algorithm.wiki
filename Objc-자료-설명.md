### 1. 개요
Foundation이라는 Framework 안에 Collections 존재하고  Collections은 다음과 같이 분류  
(Collections : to store and iterate groups of objects or values.)  

- Basic Collections : NSArray ,NSDictionary, NSSet (NSMutableArray ,NSMutableDictionary, NSMutableSet)  
- Specialized Sets : NSCountedSet, NSOrderedSet, NSMutableOrderedSet  
- Pointer Collections : NSPointerArray, NSMapTable, NSHashTable  


### 2. 예시  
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



