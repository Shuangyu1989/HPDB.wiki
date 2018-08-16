## iOS
### 一、enable swift settings
+ ***optional:*** 如果是oc的老项目,project setting中可能没有swift相关设置,随便建一个swift文件,根据xcode提示enable swift设置即可
+ target -> Build Settings：
    + Defines Module: YES
    + Always Embed Swift Standard Libraries: YES
    + Install Objective-C Compatibility Header: YES
### 二、import offline related frameworks

+ 将HPDB.framework拖入target -> General -> Embedded Binaries中


## Android
### 一、enable kotlin settings
+ 在project build gradle 中添加kotlin配置
```
buildscript {
    ext.kotlin_version = '1.2.41'

    dependencies {
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
    }
}
```
+ 在module build gradle 中添加kotlin配置
```
apply plugin: 'kotlin-android'
apply plugin: 'kotlin-kapt'
...
dependencies {
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
}
```

### 二、import offline related aar

+ 将HPDB.aar 添加到 project/app/libs目录下
+ 在project build gradle 中添加kotlin配置
```
allprojects {
    repositories {
        ...
        flatDir {
            dirs 'libs'
        }
    }
}
```
+ 在module build gradle 中添加kotlin配置
```
dependencies {
    implementation 'net.zetetic:android-database-sqlcipher:3.5.9@aar'
    implementation 'com.breeze.rkhd.hpdb:hpdb@aar'
}
```

## React-Native