## ASTとは

プログラミングコードを構文木として表し、実行に必要無い情報(コメントなど)を取り除き、意味に関係ある情報のみを取り出した(抽象した)木構造の事。

参考: [wikipedia](https://ja.wikipedia.org/wiki/%E6%8A%BD%E8%B1%A1%E6%A7%8B%E6%96%87%E6%9C%A8#:~:text=%E6%8A%BD%E8%B1%A1%E6%A7%8B%E6%96%87%E6%9C%A8%EF%BC%88%E3%81%A1%E3%82%85%E3%81%86%E3%81%97%E3%82%87%E3%81%86,%E6%9C%89%E5%90%91%E6%9C%A8%E3%81%A7%E3%81%82%E3%82%8B%E3%80%82)

## scalmetaによるASTの走査

Scalametaが提供する、`SyntacticDocument`, `SemanticDocument`に対する `collect` などの走査は、深さ優先で全てのノードを走査する

- 走査順序
    - <img width="25%" src="https://github.com/tkfmst/scalafix-rules/assets/8873008/6a43c442-f7ce-474f-b2da-b158fd115a0b" alt="Depth-first-tree" /> <a href="#license1">出典</a>
- 走査イメージ
    - <img width="20%" src="https://github.com/tkfmst/scalafix-rules/assets/8873008/4a11de90-6a62-43a6-b8e5-c42918789204" alt="Depthfirst" /> <a href="#license2">出典</a>

## 出典

<ol>
    <li><span id="license1"><a href="https://de.wikipedia.org/wiki/Benutzer:Derwok" class="extiw" title="de:Benutzer:Derwok">Wolfram Esser</a> - Copied over from german Wikipedia where it was saved under the name Tiefensuche.png. The original text for the picture was:Beschreibung:Tiefensuche: Beispielbaum mit Reihenfolge, in der die Baumknoten besucht werdenQuelle:Eigene ZeichnungErsteller:<a href="https://de.wikipedia.org/wiki/Benutzer:Derwok" class="extiw" title="de:Benutzer:Derwok">Wolfram Esser</a>Copyright Status:GNU Freie Dokumentationslizenz, <a href="http://creativecommons.org/licenses/by-sa/3.0/" title="Creative Commons Attribution-Share Alike 3.0">CC 表示-継承 3.0</a>, <a href="https://commons.wikimedia.org/w/index.php?curid=354665">リンク</a>による</span></li>
    <li id="license2"><a href="http://www.gnu.org/licenses/old-licenses/fdl-1.2.html" title="GNU Free Documentation License 1.2">GFDL 1.2</a>, <a href="https://commons.wikimedia.org/w/index.php?curid=300128">リンク</a></li>
</ol>
