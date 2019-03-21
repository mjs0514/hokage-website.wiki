1. 빌드시 성능 위한 작업 고려
* 코드 스플릿(lazy loading) : https://webpack.js.org/guides/code-splitting/
* splitChunk 공부해서 옵션을 적용해야 할 듯

> CommonsChunkPlugin이 웹팩4에서 optimize 속성의 splitChunks로 이전되었습니다. 
> 아래의 예시는 청크간에 겹치는 패키지들을 별도의 파일로 추출해주는 코드입니다. 벤더(vendor)라고 표현하죠. 웹팩3까지는 직접 벤더를 지정해야 했지만, > 웹팩4에서는 알아서 벤더를 만들어줍니다. 
> 벤더를 만드는 이유는 다음과 같습니다. A 청크가 (a, b, c) 패키지를 가지고 있고, B 청크가 (a, b, d) 패키지를 가지고 있다면, a와 b 패키지가 겹치기 때문에 두 번 불러와서 쓸데없는 용량을 잡아먹습니다. 이런 것은 vendor~A~B (a, b)로 만들어주고, A 청크는 (c), B 청크는 (d)로 만들어 중복을 최소화해줍니다.

```javascript
optimization: {
  splitChunks: {
    cacheGroups: {
      vendor: {
        chunks: "initial",
        test: path.resolve(__dirname, "node_modules")
        name: "vendor",
        enforce: true
      }
    }
  }
}
```

```javascript
Previously in v3, we used runtime and vendor chunks like so.

{
  plugins: [
    new webpack.optimize.CommonsChunkPlugin({
      name: ["runtime"],
      minChunks: Infinity,
    }),
    new webpack.optimize.CommonsChunkPlugin({
      name: "vendor",
      minChunks: ({ resource }) => /node_modules/.test(resource),
    }),
  ]
}
In v4, this roughly translates to…

{
  optimization: {
    runtimeChunk: "single", // enable "runtime" chunk
    splitChunks: {
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: "vendor",
          chunks: "all"
        }
      }
    }
  }
}
```
2. 인증, 인가 설계(rbac, jwt token, restful api design 등등)
4. PR 또는 commit message 작성 규칙 만들기 (toast github 참고)
5. 라이센스 관련 작업 (먼 미래)