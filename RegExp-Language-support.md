Welcome to the ballerina-lang wiki!

RegExp Demo

1.
```ballerina
regexp:RegExp phoneNoPattern = re `(\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4})`;
```

2.
```ballerina
string dashOrWSpacePattern = string `[-.\s]`;
```

3.
```ballerina
string conversation = string `Person 1: Hey, can you give me your phone number?
Person 2: Yeah, sure. It's (555) 123-4567.
Person 1: Great, thanks. Here's my number: 987-654-3210.`;
```

4.
```ballerina
boolean hasPhoneNumbers = conversation.includesMatch(phoneNoPattern);
```

5.
```ballerina
io:println("Has phone numbers:", hasPhoneNumbers);
```

6.
```ballerina
// Find the first phone number
    regexp:Span? firstNumber = phoneNoPattern.find(conversation);
```

7.
```ballerina
function printSpan(regexp:Span? span) {
    if span is () {
        io:println("No match found");
        return;
    }
    io:println(string `Matched Substring: ${span.substring()} start: ${span.startIndex} end: ${span.endIndex}`);
}
```

8.
```ballerina
printSpan(firstNumber);
```

9.
```ballerina
// Find all phone numbers
    regexp:Span[] allNumbers = phoneNoPattern.findAll(conversation);
```

10.
```ballerina
foreach var item in allNumbers {
        printSpan(item);
    }
```

11.
```ballerina
const REPLACE = "***-***-***";
```

12.
```ballerina
// Redact first phone number
    string redactedFirstNumber = phoneNoPattern.replace(conversation, REPLACE);
```

13.
```ballerina
io:println(redactedFirstNumber);
```

14.
```ballerina
// Redact all phone numbers
    string redactedAllNumber = phoneNoPattern.replaceAll(conversation, REPLACE);
```

15.
```ballerina
io:println(redactedAllNumber);
```