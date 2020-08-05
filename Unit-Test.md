### 正确认识单元测试  
#### 什么是单元测试  
- 单元测试相对于集成测试来说，测试粒度更小一些。集成测试的测试对象是整个系统或者某个功能模块。比如测试用户注册、登录功能是否正常，是一种端到端的测试  
- 单元测试的测试对象是类或者函数，用来测试一个类和函数是否都按照预期的逻辑执行  
#### 为什么要写单元测试  
- 有效地为重构保驾护航，也是保证代码质量最有效的两个手段之一（另一个是 Code Review）  
- 能有效地帮你发现代码中的 bug  
- 能帮你发现代码设计上的问题：如果很难为其编写单元测试，或者单元测试写起来很吃力，需要依靠框架很高级的特性才能完成，往往就意味着代码设计得不够合理  
#### 怎么写单元测试  
- Jest  
作为一个单元测试框架，都会具备如下基本的能力
1. 匹配器 Matchers  
1-1. 浅比较/深比较（toBe,toEqual）  
1-2. 真假：undefined、null、boolean(toBeNull, toBeUndefined)  
1-3. 数字/字符串/数组与迭代器/异常  
2. 异步能力（done/return）
3. 装载与卸载：beforeEach/afterEach/强大的 Mock 能力/afterAll，同时可通过 describe 限定作用域范围  
4. **强大的 Mock 能力**  
在 Jest 中，Mock 主要分为如下 3 类  
4-1 Mock Functions  
- jest.fn => mockFn  
- mockFn.mock.(calls|results|instances)  
- mockFn.(mockReturnValueOnce|mockReturnValue|mockResolvedValue|mockImplementation|mockImplementationOnce|mockReturnThis|mockName)  
4-2 Mock Module  
- jest.mock  
4-3 Manual Mock  
- 约定文件夹名称为：`__mocks__`  
- 用户模块需要显示调用 jest.mock  
> 在 Jest 中如果想捕获函数的调用情况，则该函数必须被 mock 或者 spy，jest.spyOn()是 jest.fn() 的语法糖，它创建了一个和被 spy 的函数具有相同内部代码的 mock 函数，使用它可以轻松监控一个对象函数的调用情况，函数原型：jest.spyOn(object, methodName)。
5. setup 扩展能力(未使用过  
  
- Enzyme  
> Enzyme is a JavaScript Testing utility for React that makes it easier to test your React Components' output  
> Enzyme's API is meant to be intuitive and flexible by mimicking jQuery's API for DOM manipulation and traversal.  

1.三种渲染方式：mount、shallow、render  
2.常用api：（find/prop/simulate/at/update/debug...）
  

#### 小坑  
1. className为undefined  
2. ServiceContext  