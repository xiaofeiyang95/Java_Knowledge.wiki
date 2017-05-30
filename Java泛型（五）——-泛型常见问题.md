**1.不能用基本类型实例化类型参数**

不能用类型参数代替基本参数。因此，没有Pair<double>，只有Pair<Double>，因为类型擦除后，Pair类含有的是
Object类，而Object类不能存储double值。

**2.运行时类型查询只适用于原始类型**

虚拟机中的对象总有一个特定的非泛型类型。因此，所有的类型查询只产生原始类型。
比如：```if(a instanceof Pair<String>) //ERROR```是会报错的，它只能检查它是否为Pair类型。

**3.不能创建参数化类型的数组**

比如，```Pair<String>[] table = new Pair<String>[10];//Error```因为擦除后，table为Pair类型，即
```Object[] objarray = table```，那么数组中就允许添加非String类型元素，这样必然导致错误发生。

**4.使用@SafeVarages标注来消除创建泛型数据的有关限制**
```
public class Test {
    
    public static void main(String[] args){
        Pair<String> pair1 = new Pair<>("first1","second1");
        Pair<String> pair2 = new Pair<>("first2","second2");
        Collection<Pair<String>> table = new ArrayList<>();
        addAll(table,pair1,pair2);
        for (Pair<String> p : table) {
            System.out.println("First:" + p.getFirst() + "\nSecond:" + p.getSecond());
        }
    }

    @SafeVarargs
    private static <T> void addAll(Collection<T> coll, T... ts){
        coll.addAll(Arrays.asList(ts));
    }
}
```
**5.不能实例化类型变量**

不能使用像new T(...),new T[...]或T.class这样的表达式中的类型变量。
但你可能会问，在ArrayList源码中使用使用了泛型数组的啊：
```
public class ArrayList<E>{
    private E[] elements;
    ...
    public ArrayList(){ elements = (E[])new Object[10];}
```
但注意到它虽然是用来泛型数组声明，但并没有用它实例化啊，它使用的是Object来实例化的。

**6.泛型类的静态上下文中类型变量无效**
不能在静态域方法中引用类型变量，比如：
```
public class Singleton<T>{
   private static T singleton;//Error
}
```
**7.不能抛出或捕获泛型类的实例**

既不能抛出也不能捕获泛型类对象，如下：
```
public class Problem<T> extends Exception {...}  //Error--can't extend Throwable

public static <T extends Throwable> void dowork(T t) throws T{...} // It's Ok
```

**8.注意擦除后的冲突**

当泛型类型被擦除时，无法创建引发冲突的条件。如下：
```
public class Pair<T>{
   //无法创建
   public boolean equals(T value) { return first.equals(value) && second.equals(value); }
}
```
考虑一个Pair<String>，它包括两个方法：
boolean equals(String) // define in Pair<T>
boolean equals(Object) // inherited from Object
但，我们经过擦除后，equals(T)就变为equals(Object)，与Object.equals方法冲突。


