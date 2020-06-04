* JAVA Promise

usage :     
`
Promise.begin("Hello")     
.onThen((p, i) -{     
    p.resolve((String)i + ", "); // "Hello, "     
})     
.onThen((p, i) -{     
    p.resolve((String)i + "World"); // "Hello, World"     
})     
.onThen((p, i) -{     
    p.resolve((String)i + "!"); // "Hello, World!"     
})     
.onThen((p, i) -{     
    p.reject(new Exception((String)i));     
})     
.onCatch((error) -{     
    System.out.println("" + error.toString());     
});     
`