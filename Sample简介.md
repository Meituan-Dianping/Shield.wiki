## Sample主页面
<img src="https://p1.meituan.net/dpnewvc/081b620eb31bb2ab6f343eb09dd4d00c62126.png" alt="Demo主页面" style="width: 50px;"/>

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
效果图：

<img src="https://p0.meituan.net/dpnewvc/3888e49bbecf6e94cc952c274ffbe99b122331.png" alt="Default divider" style="width: 250px;"/>

<img src="https://p1.meituan.net/dpnewvc/964830ab9f78e89e2bcda2e71354cfa3124224.png" alt="Divider-row1" style="width: 250px;"/>

<img src="https://p0.meituan.net/dpnewvc/9fcc333873c6151751bb011303de98de136565.png" alt="Divider-row2" style="width: 250px;"/>

<img src="https://p0.meituan.net/dpnewvc/15f551db565742bede05d0ce5f83d73c136336.png" alt="Divider-section1" style="width: 250px;"/>

<img src="https://p0.meituan.net/dpnewvc/31148c9a19922554717d2312a78bbe69139463.png" alt="divider-section2" style="width: 250px;"/>

## Feature2 - Status
Shield的加载更多与功能刷新。

CellStatus.LoadingStatus具备以下个状态:Loading Failed Empty Done Unknown
CellStatus.LoadingMoreStatus具备以下几个状态:Loading Failed Done Unknown

<img src="https://p0.meituan.net/dpnewvc/02bd9357786c99b98d947448925e856399624.png" alt="Drawing" style="width: 250px;"/>

<img src="https://p0.meituan.net/dpnewvc/87b6bc93b7456064446f4ca88481f039107159.png" alt="Drawing" style="width: 250px;"/>

<img src="https://p1.meituan.net/dpnewvc/d212e440e35167cf788ced19591823b3101526.png" alt="Drawing" style="width: 250px;"/>

<img src="https://p1.meituan.net/dpnewvc/7daba0ed11fef8ea4e60bf3aa036cdd1120039.png" alt="Drawing" style="width: 250px;"/>

<img src="https://p0.meituan.net/dpnewvc/8c9b2e166670137a7a07e817e503db31120720.png" alt="Drawing" style="width: 250px;"/>

## Feature3 - Basic Feature & Click
自定义Module, Section, Row级别的点击事件

<img src="https://p0.meituan.net/dpnewvc/86e3df2a5c97e02237bfe0d06f669cbe142603.png" alt="basic_feature_click" style="width: 250px;"/>

#### Feature4 - HeaderFooter & Click
实现Section级别的Header & Footer

<img src="https://p1.meituan.net/dpnewvc/5644be4a6133751b512bbde95cc23c7e141106.png" style="width: 250px;"/>

#### Feature5 - linkType
实现Section前后之间的拼接状态。

<img src="https://p0.meituan.net/dpnewvc/6a3771161fd05c0237cead7e5d0bbea8307698.png" style="width: 250px;"/>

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
#### Feature6 - MixFeature
以上各Feature的糅合实现。例子中包括3个section, 定制divider, Loading, Failed, Empty, More, LinkType, 以及各模块之间的通信

<img src="https://p0.meituan.net/dpnewvc/1fa426c0646dde10a33fe842bc7fa9c9214730.png" style="width: 250px;"/>

