vue 的核心是viewModel 驱动视图  
发布订阅模式 重新定义数组的getter和setter方法，进行依赖收集，数据更新时通知依赖组件更新视图。
响应式的主要操作发生在 beforCreate 之后 created之前
 Object.definProperty(objectkey，'__ob__',{value,enumberable}) // 给属性设置__ob__ 表示该属性已经被检测了  


### dep  
dep.depend() 收集依赖 dep.notify() 派发更新 // 收集的是watcher 
### 什么时候  
获取值的时候，收集依赖 更新值得时候，派发更新 所以要用到 Object.defineProperty()




## 什么是响应式  
修改数据时，对应的视图会随之改变 数据改变，页面改变 数据改变，使用该数据的页面、计算属性、侦听器都会再执行一次  

## Object.defineProprty
  
## 观察者模式

### observe 响应式的入口  
判断是否是对象 不是 return  
判断对象是否已经有__ob__（是否被监测过） 有 return 对象.__ob__; 如果没有，就给对象创建__ob__（new Observer()）最后return 对象（不是对象__ob__）  实际使用到这个方法的地方并没有接收这个return的，为什么要return呢？？  
    
### Observer 观察者  
里面 new Dep()  
设置 data 的 __ob__ 的内容 Object.defineProperty(data, '__ob__', {value: new Observer() 的值, enumberable, writable, cinfigurable})  
如果是对象执行 this.walk(data); 遍历key 执行 defineReactive()  
  
### defineReactive  给obj的key添加get和set，使其具有收集依赖和派发更新的能力，同时new Dep() 收集依赖和派发更新
new Dep();
执行observe();给下一级对象添加__ob__  
将一项key 变得可以劫持收集 调用 Object.defineProperty()
get 中 dep.depend()  
set 中 新赋值的也要添加__ob__ 执行observe(newValue)  dep.notify()


# 初始化数据并且转化为响应式的过程  
instance/index.js initMixin initState initData   
* initData 获取data，同时保存到vm._data 
* 设置代理，访问data就相当于访问_data  
*  observe(data)  
   - 不处理简单类型的数据  
   - 为data生成__ob__对象，并返回  
   - new Observer(data)  
    - 在循环中使用defineReactive处理data的每个属性  
       - 为每个属性创建dep对象，用来收集依赖和派发更新  
       - get方法中收集依赖  
       - set方法中派发更新




### 数组  
push pop unshift shift splice sort reverse  
重写这些方法 
* 实现原有功能
* 派发更新  
在原型上修改  



# vue响应式原理
### observe
<code>
/*
  判断传过来的value中是否已经存在__ob__属性  
    存在直接return value.__ob__  
    不存在 new 一个 Observer 实例，并将这个实例return  
      Observer：  
 */  
</code>
### Observer
<code>
/*
  给传过来的 value 对象设置属性 __ob__ 值为当前的实例  
    当前实例：  
      value：传过来的value  
      dep -> new Dep() 
  遍历传过来的value的key，依次调用 denfineReactive方法  
 */  
</code>
### defineReactive
<code>
/*
  dep -> new Dep()  
  获取传过来的对象自己的getter和setter  
  调用observe方法，也就是给传过来的对象添加__ob__  
  调用Object.defineProperty() 在get和set中处理  
    get：判断 Dep.target是否存在，存在 dep.depend()   
    set：给新赋的值 调用 observe(newValue) dep.notify()  
  return dep
 */
</code>
### depend
<code>
 /* 
  判断Dep.target是否存在
  Dep.target 调用addDep(当前的dep实例)
 */
</code>
### addSub
<code>
 /*
    向dep.subs里面添加watcher实例 
   */
</code>
### notify
<code>
 /*
    过滤掉当前dep实例subs属性中空的项，（清除空watcher）
    按照里面值的id进行一个排序
    当前dep的subs调用update()
   */
</code>
## 数组的响应式的实现
<code>
Observer中 添加 __ob__ 之后
push pop shift unshift splice sort reverse
 基于Array的原型创建一个对象 arrayMethods 
	给arrayMethods重写这7个方法 如果是赋值，还要新的值进行observe，在这里手动的触发__ob__.dep.notify();
	给当前数组实例的__proto__ 添加这几个方法
</code>

## watcher
<code>
this.value = this.get()
	给Dep.target 静态属性赋值 当前的watcher实例
	读取 new Watcher时传过来的第二个参数 (data.a)，相当于触发了a的get方法，就触发了之前Object.definePropety()中设置的
</code>

https://v2.vuejs.org/v2/guide/security.html