# 调研结果

1. folkloreinc/laravel-graphql 已归档
1. nuwave/laravel-graphql-relay 
1. nuwave/lighthouse
1. thecodingmachine/graphqlite
1. Ecodev/graphql-doctrine

以上无论是否活跃多是面向热门框架的，带有大量的ORM之类的功能，考虑这个项目主要在于请求的中转，不承载过重的业务逻辑，所以这方面基本上用不上。graphqlite看上去比较贴近目标，但在尝试使用的时候，发现几个问题：1.使用缓存和容器这方面设计有些过重了；2.我可能不太习惯于基于注解和类型声明反射来映射Schema的方式，调试难度过高。