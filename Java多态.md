#### 定义
> 多态是同一个行为具有多个不同表现形式或形态的能力；
多态就是同一个接口，使用不同的实例而执行不同操作。

![多态类比图.png](http://upload-images.jianshu.io/upload_images/2744546-b1964e5df2a33355.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

如上图，当我们选择打印文件时，可以根据用户的选择，打印出不同类型的文件。

#### 多态的必要性：继承、重写和父类引用指向子类对象。

- 什么叫做父类引用指向子类对象？
比如:
```
Parent p = new Child();
```
其中p即为父类引用，指向的是一个new Child()对象。

#### 多态的实例

```
public abstract class Animal {
    abstract void eat();
}

public class Cat extends Animal {
    @Override
    void eat() {
        System.out.println("吃鱼");
    }

    void work(){
        System.out.println("抓老鼠");
    }
}

public class Dog extends Animal{
    @Override
    void eat() {
        System.out.println("吃骨头");
    }

    void work(){
        System.out.println("看家");
    }
}

public class Test {
    public static void main(String[] args){
        show(new Cat());    //以Cat对象调用show方法
        show(new Dog());    //以Dog对象调用show方法
        Animal a = new Cat(); //向上转型
        a.eat();  //调用的是Cat的eat方法
        Cat c = (Cat) a;    //向下转型
        c.work(); //调用的是Cat的work方法
    }

    public static void show(Animal a){
        a.eat();
        if (a instanceof Cat){
            Cat c = (Cat) a;
            c.work();
        } else if (a instanceof Dog){
            Dog d = (Dog) a;
            d.work();
        }
    }
}

输出结果：
吃鱼
抓老鼠
吃骨头
看家
吃鱼
抓老鼠
```

#### Java虚函数
> Java中其实没有虚函数的概念，它的普通函数相当于C++的虚函数，动态绑定是Java的默认行为。如果Java中不希望
某个函数具有虚函数的特性，可以加上final关键字变为非虚函数。实际上Java抽象函数就是纯虚函数形式。

#### 动态绑定
> Java的动态绑定又称为运行时绑定。即程序会在运行时自动选择调用哪个方法。

```
public class son extends Father
Son son = new Son();
son.method();
```
**动态绑定过程**
- 首先，编译器根据对象的声明类型和方法名，搜索Son和Father类的“方法表”，找出所有属性为public的method方法。
- 然后，根据方法的“签名”(名称和参数列表)找出完全匹配的方法
- 如果时private、static、final方法或是构造器，则编译器明确地知道调用哪个方法，这种调用方法称为“静态调用”。
- 调用方法：如果子类Son定义了method方法，则直接调用子类中的方法；如果子类中没有定义相应的方法，则到父类中找。

 #### 多态的实现方式
- 重写
- 接口：比如把我们上面的Animal抽象类修改为interface也是可以的
- 抽象类和抽象方法

#### 总结
- 使用父类类型的引用指向子类的对象；
- 该引用只能调用父类中定义的方法和变量；
- 如果子类中重写了父类中的一个方法，那么在调用这个方法的时候，将会调用子类的这个方法（动态调用）；
- 变量不能被重写。




