#### 重载：重载是在一个类里面，方法名字相同，而参数不同。返回类型可以相同也可以不同。
- 每个重载的方法（或构造函数）都必须有一个独一无二的参数类型列表
- 重载最常用的地方是构造器的重载

##### 重载的规则
> - 被重载的方法必须改变参数列表（参数个数或类型或顺序不一样）
> - 被重载的方法可以改变返回类型
> - 被重载的方法可以改变访问修饰符
> - 被重载的方法可以声明新的或更广的检查异常
> - 方法能够在同一个类中或者在一个子类中被重载
> - 无法以返回类型作为重载函数的区分标准

```
public class Overloading {
    public int test(){
        System.out.println("test1");
        return 1;
    }
 
    public void test(int a){
        System.out.println("test2");
    }   
 
    //以下两个参数类型顺序不同
    public String test(int a,String s){
        System.out.println("test3");
        return "returntest3";
    }   
 
    public String test(String s,int a){
        System.out.println("test4");
        return "returntest4";
    }   
 
    public static void main(String[] args){
        Overloading o = new Overloading();
        System.out.println(o.test());
        o.test(1);
        System.out.println(o.test(1,"test3"));
        System.out.println(o.test("test4",1));
    }
}
```

##### 重载与重写的区别
![重载与重写的区别.png](http://upload-images.jianshu.io/upload_images/2744546-9bea76affea98c0f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##### 总结
> 方法的重写和重载是Java多态性的不同表现，重写是父类与子类之间多态性的一种表现，重载可以理解成多态的具体
> 表现形式。