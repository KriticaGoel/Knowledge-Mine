### Phase 1 – Class loading and initialization

class Parent {

    static int a = 10;

    static {
        a = 20;
        System.out.println("Parent static block");
    }
}

class Child extends Parent {

    static int b = 30;

    static {
        b = 40;
        System.out.println("Child static block");
    }
}


Child obj = new Child();

The sequence is:
1. Parent class initialization.
2. Parent static variable initialization.
3. Parent static block.
4. Child class initialization.
5. Child static variable initialization.
6. Child static block.