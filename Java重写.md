#### 定义：重写是子类对父类的允许访问的方法的实现过程进行重新编写，返回值和形参都不能改变。

##### 重写的实例
```
//父类
public class Animal {
    public void move(){
        System.out.println("动物可以移动");
    }
}
//子类
public class Dog extends Animal {
    @Override
    public void move() {
        System.out.println("狗可以跑和走");
    }
}
//测试类
public class Test {
    public static void main(String[] args){
        Animal a = new Animal();
        Animal b = new Dog();
        a.move();
        b.move();
    }
}
运行结果：
动物可以移动
狗可以跑和走
```
在上面的方法中，虽然b属于Animal类型，但它运行的是Dog的move方法，这是因为在编译阶段，只是检查参数的引用
类型，而在运行阶段，JVM指定对象的类型并且运行该对象的方法。
```
public class Animal {
    public void move(){
        System.out.println("动物可以移动");
    }
}

public class Dog extends Animal {
    @Override
    public void move() {
        System.out.println("狗可以跑和走");
    }
    public void bark(){
        System.out.println("狗可以叫");
    }
}

public class Test {
    public static void main(String[] args){
        Animal a = new Animal();
        Animal b = new Dog();
        a.move();
        b.move();
        //无法编译通过，因为编译期检查的b为Animal类型，无法获取到Dog类型的bark方法
        b.bark();
    }
}
```
针对上个例子，这个例子在Dog类中增加了bark方法，并且在引用类型为Animal的对象b中调用该方法，但明显这样是
无法通过编译的，因为Animal类中并没有bark方法。

##### 方法的重写规则
> - 参数列表必须完全与被重写方法的相同
> - 返回类型必须完全与被重写方法的返回类型相同
> - 访问权限不能比父类中被重写的方法的访问权限更低。比如：如果父类的一个方法被声明为public，那么在子类中
> 重写该方法就不能声明为protected
> - 父类的成员方法只能被它的子类重写
> - 声明为final的方法不能被重写
> - 声明为static的方法不能被重写，但是能够被再次声明
> - 子类和父类在同一个包中，那么子类可以重写父类中所有方法，除声明为private和final的方法
> - 子类和父类不在同一个包中，那么子类只能重写父类声明为public和protected的非final方法
> - 重写的方法能够抛出任何非强制异常，无法被重写的方法是否抛出该异常。但是，重写的方法不能抛出新的强制异常，
> 或者比重写方法声明的更广泛的强制性异常。
> - 构造方法不能被重写
> - 如果不能继承一个方法，则不能重写这个方法

##### super关键字：当需要在子类中调用父类的被重写方法时，要使用super关键字
```
class Animal{
   public void move(){
      System.out.println("动物可以移动");
   }
}
 
class Dog extends Animal{
   public void move(){
      super.move(); // 应用super类的方法
      System.out.println("狗可以跑和走");
   }
}
 
public class TestDog{
   public static void main(String args[]){
 
      Animal b = new Dog(); // Dog 对象
      b.move(); //执行 Dog类的方法
 
   }
}

输出结果：
动物可以移动
狗可以跑和走
```