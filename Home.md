## Gym
All the methods below are followed by extension. it just make your stronger. You just using a correct namespace and the extension methods can be invoke with property instance. 

Gym 中的所有方法都是任何实例的扩展。只要引用正确的命名空间即可使用这些扩展方法。

## Install from nuget （从 Nuget 进行安装）
>Install-Package Gym

## System
### String

* IsNullOrEmpty()
* IsNullOrWhiteSpace()    
* String.IsMatch(string pattern)    
* StringFormat(params object[] args)
* ToBase64String(Encoding encoding)
* FromBase64String(Encoding encoding)
* ToBytes(Encoding encoding)
* FromBytes(Encoding encoding)
* Substring(int index, int length, string append)

### Generic
* Join&lt;T>(string seperator)
* ForEach;T>(Action<T> action)
* GetOrDefault&lt;TKey,TValue>(TKey key, TValue defaultValue)
* AddIfNotContains&lt;TKey,TValue>(TKey key, TValue value)
* Merge&lt;TKey>(TKey key, object value)
* AddOrMerge&lt;TKey>(TKey key, object value)


### DateTime

* DayOfWeekChineseString()
* GetFirstInMonth();
* GetLastInMonth()
* ToChineseDateString()
* ToChineseDateTimeString()

### Object
* To&lt;T>(T defaultValue)

## Text.RegularExpressions

* IsMatchChinaMobile()
* IsMatchUrl()
* IsMatchEmail()
* IsMatchChineseIdNumber()
* IsMatchChinaPostCode()
* IsMatchChinaPhone()
* IsMatchChinese()

## Linq

* IPagedCollection&lt;T> Paged(int page,int itemPerPage) 