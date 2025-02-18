# 自分用メモ

## ◯gitサブモジュール作成
git submodule add https://github.com/yu-ituki/***.git ***  
  
## ◯Vortexゲーム新規追加
https://github.com/Nexus-Mods/Vortex/wiki/MODDINGWIKI-Developers-General-Creating-a-game-extension

NexusModにアップロードしたい場合は  
https://github.com/Nexus-Mods/Vortex/wiki/LEGACY-General-Packaging-extensions  

だいぶ長いので割愛。  
ゲームによってModの導入方法が大きく異なるため、javascriptで割とガリガリ書く感じになる。  
簡単にいえばModごとに「どういった種類のModか」を判別して、それと対になるインストール関数を用意し、  
function main() の context.registerInstaller() で登録する感じ。  
雛形となるindex.jsをコピペして定数を書き換えれば多少は楽だが、ゲームごとにケースバイケースなので  
素直に頑張って書いたほうが総合的に楽な気がする。  