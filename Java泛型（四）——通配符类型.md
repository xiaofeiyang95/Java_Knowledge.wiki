**上边界通配符**：使用extends关键字来定义其上界

比如，```Pair<? extends Employee>```表示任何泛型Pair类型，它的参数类型是Employee的子类，假设Manager
类是Employee的子类，那么Pair<Manager>是成立的。

**下边界通配符**：使用super关键字来定义其下界

比如，```Pair<? super Manager>```表示任何泛型Pair类型，它的参数类型是Manager的父类，即Pair<Employee>
是成立的。

