### 公式ドキュメント

https://nestjs.com/

### 補足
2024年11月時点

### Nest.jsとは


### Nest.jsの特徴


### Nest.jsの導入
***Nest.jsを導入***します。
```
 npm i -g @nestjs/cli
```
新規作成をしていきます。
```
$ nest new project-name
$ cd project-name
$ npm start
```
- localhost:3000

### 概念


![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/554ede36-283e-2906-357a-5136cfc87052.png)

 > 引用 https://qiita.com/to3izo/items/ecbec71817ab589f87d7



# ファイルの作成方法
#### モジュール作成

```
$ nest g module posts

CREATE src/posts/posts.module.ts (82 bytes)
UPDATE src/app.module.ts (312 bytes)
```

#### コントローラー作成方法
```
$ nest g controller posts
 
CREATE src/posts/posts.controller.spec.ts (485 bytes)
CREATE src/posts/posts.controller.ts (99 bytes)
UPDATE src/posts/posts.module.ts (170 bytes)
```

#### サービス作成方法
サービスの作り方です。

```
% nest g service post
s
CREATE src/posts/posts.service.spec.ts (453 bytes)
CREATE src/posts/posts.service.ts (89 bytes)
UPDATE src/posts/posts.module.ts (248 bytes)
```

