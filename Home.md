[![ALIS](https://github.com/AlisProject/tip-verification/blob/277dbbf5a5ffc97785ab557b6e5f8d0868e144ad/src/image/logo.png)](https://prtimes.jp/main/html/rd/p/000000005.000027792.html)  

マイクロソフト社との[投げ銭API開発のための協業](https://prtimes.jp/main/html/rd/p/000000005.000027792.html)に関連するリソースを管理するリポジトリ。  
このWikiでは検証用のコードを用いて、実際に検証環境を構築するための情報を記載します。

### 構築する環境
このリソースにより、以下のミニマムの検証環境を構築できます。

- **Azure上にEthereumで構築したPoAのプライベート(or コンソーシアム)チェーンにおいて、ERC20トークンをgas不要で投げ銭できる**
    - MetaMask使用
    - gas不要でメインネットと同様の動きをする環境
    - HTMLフォームなど、動作検証のための最小限のUIを含む