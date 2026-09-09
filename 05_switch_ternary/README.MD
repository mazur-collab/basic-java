# Switch, ternary

## Ternary operator

```java

int result = condition ? 1 : 0;

```


## Switch

### prior Java 12
```java
int no = 3;
switch(no) {
    case 1:
        System.out.println("1");
    case 3:
        System.out.println("3");
        break;
    case 4:
        System.out.println("4");
    default:
        System.out.println("which one?");
}
```

### after Java 12
```java
int no = 3;
switch(no) {
    case 1, 3 -> System.out.println("1");
    case 5    -> System.out.println("5");
    case 4    -> System.out.println("4");
    default   -> System.out.println("which one?");
}
```

### after Java 13
```java
int caseVal = 3;
int result = switch (caseVal) {
    case 1:
    case 3:
        System.out.println("Print 1" );
        yield 10;
    case 4:
        System.out.println("Print 3" );
        yield 20;
    case 5:
        System.out.println("Print 4" );
        yield 40;
    default:
        System.out.println("Anything else");
        yield 100;
}
```

# Task
1. Fork this repository
2. Clone your repository
3. go to the `03_switch_ternary` dir
4. `git checkout -b 03_switch_ternary`
5. create a directory called `examples`
6. **Add files with examples of:**
    - **ternary operator**
    - **switch in every option**

Files should be ready to compile like:
```java
package examples;

public class NameOfTheFile {
    public static void main( String[] args ) {
        //your code
    }
}
```

*NameOfTheFile should be changed
