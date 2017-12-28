## Sample主页面
![Sample主页面](https://p0.meituan.net/dpnewvc/c9698627b77d475b58312cf040a2cc9231972.png)

## Feature1 - Divider（分隔线）
代码示例：
```java
public interface DividerInterface {
     
    //分割线ShowType
    enum ShowType {
        TOP_END, //只展示Section顶部和底部分割线
        ALL, //展示所有分割线
        NONE, //隐藏所有分割线
        MIDDLE, //隐藏Section顶部和底部分割线,只展示Row之间分割线
        DEFAULT
    }
 
    //自定义某个Row下方的分割线View，以Drawable形式提供
    Drawable getDivider(int sectionPosition, int rowPosition);
 
    //自定义某个Row下方的分割线距Section边缘的左边距
    int dividerOffset(int sectionPosition, int rowPosition);
 
    //自定义某个Row下方的分割线是否展示
    boolean showDivider(int sectionPosition, int rowPosition);
     
    //自定义某个Section的分割线ShowType
    ShowType dividerShowType(int sectionPosition);
}
```
- 默认divider, section以及section中的每个row中均有分隔线：

![Default divider](https://p0.meituan.net/dpnewvc/0bd70bfe21220295e07dda2ab77ea02953822.png)

- 自定义的分割线：

![Divider-row1](https://p1.meituan.net/dpnewvc/571702f95009e3086cc78813de4bb61058134.png)

- 隐藏俩row之间的分割线:

![Divider-row2](https://p0.meituan.net/dpnewvc/7341634479b49eb5d658bef801e7daca63620.png)

![Divider-section1](https://p1.meituan.net/dpnewvc/d0768f74eb522b7f4d6554becf3dda3361780.png)

![divider-section2](https://p0.meituan.net/dpnewvc/3658fc54cbc0d3cda39592c59286970c63095.png)

## Feature2 - Status
Shield的加载更多与功能刷新。

CellStatus.LoadingStatus具备以下个状态:Loading Failed Empty Done Unknown
CellStatus.LoadingMoreStatus具备以下几个状态:Loading Failed Done Unknown

![loading empty](https://p1.meituan.net/dpnewvc/b44091607f01047f6e185c91f3fec12b54553.png)

![loading more](https://p0.meituan.net/dpnewvc/5e9433d85bbeb9d216904f5214c436e753062.png)

![loading retry](https://p0.meituan.net/dpnewvc/6274b7a9557aec33ee370d45883a79b562499.png)

![loadingmore_retry](https://p1.meituan.net/dpnewvc/2ca66b95216fb510e45eed5b416ce22663320.png)

## Feature3 - Basic Feature & Click
自定义Module, Section, Row级别的点击事件

![basic_feature_click](https://p1.meituan.net/dpnewvc/febab0727acac3566ef089c1b2e292de62431.png)

## Feature4 - HeaderFooter & Click
实现Section级别的Header & Footer

![feature4](https://p0.meituan.net/dpnewvc/b15c81e18d6ab7cdb298bd3ff5dd714464134.png)

## Feature5 - linkType
实现Section前后之间的拼接状态。

![linktype](https://p0.meituan.net/dpnewvc/fbca7f0de9cdad83bc1cb6a0bb84d6c452604.png)

代码示例：
```java
public class LinkType {

    public enum Previous {
        //section之间不连接
        DEFAULT,
        //与前一个section连接
        LINK_TO_PREVIOUS,
        //禁止前一个section与我连接
        DISABLE_LINK_TO_PREVIOUS
    }

    public enum Next {
        //section之间不连接
        DEFAULT,
        //与后一个section连接
        LINK_TO_NEXT,
        //禁止后一个section与我连接
        DISABLE_LINK_TO_NEXT
    }
}
```
## Feature6 - MixFeature
以上各Feature的糅合实现。例子中包括3个section, 定制divider, Loading, Failed, Empty, More, LinkType, 以及各模块之间的通信

![mix feature](https://p1.meituan.net/dpnewvc/2a67b7228364fd8c57fed1355c78d6c237806.png)