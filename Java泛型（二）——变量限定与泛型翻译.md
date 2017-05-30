#### 类型变量的限定
我们先看一个泛型方法的例子，选出数组中最小的元素
```
public class ArrayArg {
    public static <T> T min(T[] a){
        if (a == null || a.length == 0) return null;
        T smallest = a[0];
        for (int i = 1; i < a.length; i ++)
            if (smallest.compareTo(a[i]) > 0)   smallest = a[i];
        return smallest;
    }
}
```
但实际上，这样的代码是无法通过编译的，因为我们在比较元素时，调用了compareTo方法，而这个方法必须是要
实现了Comparable接口的对象才可以使用的方法，但我们对泛型T并没有任何限制，因此会产生错误。修改如下：
```
public static <T extends Comparable> T min(T[] a) { ... }
```
也许在这里你会纳闷，为什么这里不用implement而是使用extends呢？毕竟Comparable是一个接口，而不是一个类。
实际上，在泛型设计中，使用extends关键字表示绑定类型的子类型，使用方法是```<T extends BoundingType>```
其中BoundingType表示绑定类型的子类型，而子类型可以是类，也可以是接口。

若要求其为Number的子类，则可以这么表示： ```<T extends Number>```

若要求添加多个限定，则可以这么表示: ```<T extends Comparable & Serializable>```

#### 类型擦除
> 虚拟机中没有泛型类型对象——所有对象都属于普通类。无论何时定义一个泛型类型，都自动提供一个相应的原始类型。
原始类型的名字就是删除类型参数后的泛型类型名。擦除类型变量，并替换为限定类型（无限定类型的变量用Object）。

**无限定类型的变量用Object替换**
```
//原始类型
public class Pair<T,U> {
    private T first;
    private U second;

    public Pair(T first, U second) {
        this.first = first;
        this.second = second;
    }

    public T getFirst() {
        return first;
    }

    public void setFirst(T first) {
        this.first = first;
    }

    public U getSecond() {
        return second;
    }

    public void setSecond(U second) {
        this.second = second;
    }
}

//擦除后
public class Pair{
    private Object first;
    private Object second;

    public Pair(Object first, Object second) {
        this.first = first;
        this.second = second;
    }

    public Object getFirst() {
        return first;
    }

    public void setFirst(Object first) {
        this.first = first;
    }

    public Object getSecond() {
        return second;
    }

    public void setSecond(Object second) {
        this.second = second;
    }
}
```
**含有限定类型的将第一个限定的类型变量替换为原始类型**
```
//原始类型
public class Interval<T extends Comparable & Serializable> implements Serializable{
    private T lower;
    private T upper;

    public Interval(T first, T second) {
        if (first.compareTo(second) <= 0){
            lower = first;
            upper = second;
        } else {
            lower = second;
            upper = first;
        }
    }
}

//擦除后类型
public class Interval implements Serializable{
    private Comparable lower;
    private Comparable upper;

    public Interval(Comparable first, Comparable second) {
        if (first.compareTo(second) <= 0){
            lower = first;
            upper = second;
        } else {
            lower = second;
            upper = first;
        }
    }
}
```
但如果我们进行切换限定```class Interval<Serializable & Comparable>```后，擦除类型会是Serialzable吗？

实际上，如果这样做，原始类型用Serializable替换了，而编译机会在必要的时候向Comparable插入强制类型转换。
为了提供效率，应该将标签接口（即没有方法的接口）放在边界列表的末尾。

##### 翻译泛型表达式
```
Pair<Employee> buddies = ...;
Employee buddy = buddies.getFirst();
```
擦除getFirst的返回类型后将返回Object类型。编译器自动插入Employee的强制类型转换。即编译器会将这个方法调用
翻译为两条虚拟机指令：
- 对原始方法Pair.getFirst的调用
- 将返回的Object类型强制转换为Employee类型

##### 翻译泛型方法
```
public static <T extends Comparable> T min(T[] a)
```
擦除后，变为：
```
public static Comparable min(Comparable[] a)
```




