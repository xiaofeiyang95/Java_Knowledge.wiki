##### 泛型的使用主要包括：泛型类、泛型接口和泛型方法

**泛型类**
```
public class Container<K,V> {
    private K key;
    private V value;

    public Container(K k, V v){
        key = k;
        value = v;
    }

    public K getKey() {
        return key;
    }

    public void setKey(K key) {
        this.key = key;
    }

    public V getValue() {
        return value;
    }

    public void setValue(V value) {
        this.value = value;
    }
}
```
**泛型类的使用**
```
public class Test {
    public static void main(String[] args){
        Container<String,String> c1 = new Container<>("name","Java");
        Container<String,Integer> c2 = new Container<>("age",20);
        Container<Double,Double> c3 = new Container<>(1.1,2.1);
        System.out.println(c1.getKey() + " : " + c1.getValue());
        System.out.println(c2.getKey() + " : " + c2.getValue());
        System.out.println(c3.getKey() + " : " + c3.getValue());
    }
}
```

**泛型接口的定义**
```
public interface Generator<T> {
    public T next();
}
```

**泛型接口的实现**
```
public class FruitGenerator implements Generator<String> {
    private String[] fruits = new String[]{"Apple","Banana","Pear"};
    @Override
    public String next() {
        Random random = new Random();
        return fruits[random.nextInt(3)];
    }
}
```
**泛型接口的使用**
```
public class Main {

    public static void main(String[] args) {
        FruitGenerator generator = new FruitGenerator();
        System.out.println(generator.next());
        System.out.println(generator.next());
        System.out.println(generator.next());
        System.out.println(generator.next());
    }
}
```

**泛型方法**
> 一个基本的原则是：无论何时，只要你能做到，你就应该尽量使用泛型方法。也就是说，如果使用泛型方法可以取代将整个类泛化，
那么应该有限采用泛型方法。

```
public class Main {

    public static <T> void out(T t) {
        System.out.println(t);
    }

    public static void main(String[] args) {
        out("findingsea");
        out(123);
        out(11.11);
        out(true);
    }
}
```
泛型方法与可变参数
```
public class Main {

    public static <T> void out(T... args) {
        for (T t : args) {
            System.out.println(t);
        }
    }

    public static void main(String[] args) {
        out("findingsea", 123, 11.11, true);
    }
}
```