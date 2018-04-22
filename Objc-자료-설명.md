### 1. 개요
Foundation이라는 Framework 안에 Collections 존재하고  Collections은 다음과 같이 분류  
(Collections : to store and iterate groups of objects or values.)  

- Basic Collections : NSArray ,NSDictionary, NSSet (NSMutableArray ,NSMutableDictionary, NSMutableSet)  
- Specialized Sets : NSCountedSet, NSOrderedSet, NSMutableOrderedSet  
- Pointer Collections : NSPointerArray, NSMapTable, NSHashTable  


### 2. 예시  
**NSDictionary**
```objc
[ dictionary 사용 ]
  
NSDictionary *homeAddressDict = @{ @"street" : @"2 Elm St.", @"city" : @"Reston" };
NSDictionary *addressesDict = @{ @"home" : homeAddressDict };
    NSDictionary *contactDict = @{ @"name" : @"Jim Ray", @"addresses" : addressesDict };

    NSLog(@"test 1 : %@", addressesDict[@"home"][@"city"]);
    NSLog(@"homeAddressDict: %@",homeAddressDict);
    NSLog(@"addressesDict: %@",addressesDict);
    NSLog(@"contactDict: %@",contactDict);

실행결과
test 1 : Reston

 homeAddressDict: {
    city = Reston;
    street = "2 Elm St.";
}

addressesDict: {
    home =     {
        city = Reston;
        street = "2 Elm St.";
    };
}

contactDict: {
    addresses =     {
        home =         {
            city = Reston;
            street = "2 Elm St.";
        };
    };
    name = "Jim Ray";
}

//test
selectedImageInfo:{
	asset array key = [1,2,];;;
	fileUrlPath = [1,2,..];;

}



```



