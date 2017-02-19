Welcome to the iOS-Human-Interface-Guidelines wiki!
* 我的翻译方式是直接翻译原文，在相应的位置插上图片，有需要的同学可以点击下面的链接，阅读该篇文档的英文版

（https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/index.html#//apple_ref/doc/uid/TP40006556-CH66-SW1).


 最新中文链接（http://idup.club/ios_human_interface_guidelines）

全文一共分为六个部分
- 1. UI Design Basics(用户界面设计基础)
  - 1.1  Designing for iOS
  - 1.2  iOS App Anatomy
  - 1.3  Adaptivity and Layout
  - 1.4  Starting and Stopping
  - 1.5  Navigation
  - 1.6  Modal Contexts
  - 1.7  Interactivity and Feedback
  - 1.8  Animation
  - 1.9  Branding
  - 1.10 Color and Typography
  - 1.11 Icons and Graphics
  - 1.12 Terminology and Wording
  - 1.13 Integrating with iOS
- 2. Design Strategies（设计策略）
  - 2.1  Design Strategies
  - 2.2  From Concept to Product
  - 2.3  Case Study: From Desktop to iOS
- 3. iOS Technology（iOS技术）
  - 3.1  3D Touch
  - 3.2  Live Photos
  - 3.3  Wallet
  - 3.4  Apple Pay
  - 3.5  Research Apps
  - 3.6  App Extensions
  - 3.7  HomeKit
  - 3.8  Multitasking
  - 3.9  Notifications
  - 3.10 Social Media
  - 3.11 iCloud
  - 3.12 HealthKit
  - 3.13 In-App Purchase
  - 3.14 Game Center
  - 3.15 iAd Rich Media Ads
  - 3.16 AirPrint
  - 3.17 Accessing User Data
  - 3.18 Quick Look
  - 3.19 Sound
  - 3.20 VoiceOver
  - 3.21 Routing
  - 3.22 Edit Menu
  - 3.23 Undo and Redo
  - 3.24 Keyboards and Input Views
- 4. UI Elements（用户界面元素）
  - 4.1  Bars
  - 4.2 Content Views
  - 4.3 Controls
  - 4.4 Temporary Views
- 5. Icon and Image Design（图标和图像设计）
  - 5.1 Icon and Image Sizes
  - 5.2 App Icon
  - 5.3 Launch Files
  - 5.4 Template Icons
  - 5.5 Web Clip Icons
  - 5.6 Creating Resizable Images 
- 6. Revision History（文档修订历史）
  - 6.1 Document Revision History


# 1.1为iOS而设计
## iOS体现了以下主旨:

- **依从性（Deference）.** 用户界面帮助人们理解和交互内容，而非与内容冲突 。
- **清晰性（Clarity）.** 每种字号下都易读的文本，准确易懂的图标，巧妙恰当的装饰，以及积极关注功能而驱动的设计。
- **纵深性（Depth）.**  视觉上的分层和逼真的动作使iOS更有活力，同时加深了用户的愉悦感和理解程度。

![photo 1](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/weather_app_7_2x.png)

无论你是重新设计一个现有的app，还是创造一个全新的app，考虑以下方式来完成你的目标：
- 1、首先，回顾过去UI对应于应用程序的核心功能，并确认其相关性
- 2、接着，基于iOS主旨（依从、清晰、纵深）来提升UI设计和用户体验。仔细且必要地添加细节和修饰。
- 3、最后，确保你所设计的UI可以适应各类的设备和模式，让用户能在尽可能多的平台上使用你的APP。

践行以上步骤时，要时刻准备着挑战先例、质疑假设，并且让内容和功能来驱动每一次设计的决定。（*译者按：先例和假设在这里的意思都是陈旧的，文中用意是鼓励设计人员突破成规*）

###依从于内容

 虽然通透、美观的界面和流畅的动画效果是 iOS 体验中最为瞩目的部分，但用户的内容才是真正的核心。

 下面这些方法可以确保你的设计追随功能，并依从于用户内容。

 -  **充分利用整块屏幕。** 「天气」 就是一个很好的范例：漂亮的全屏界面非常直观地呈现出某个地点当前天气的关键信息，而且还有
多余空间可以显示每个小时的天气数据。
> ![photo2](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/weather_focus_2x.png)


 -  **重新考虑现实感的视觉表现。**     浮雕、渐变和阴影效果有时会让界面元素变得沉重，进而对内容喧宾夺主。相反，要突出内容并让界面扮演一个辅助性的角色。
> ![photo3](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/restrain_visual_indicators_2x.png)

 -  **让半透明的界面元素来按时背后的内容。**  半透明效果（如「控制中心」）可以提供情境，帮助用户看到更多可用的内容，并给人一
种短暂停留的暗示。在 iOS 中，半透明元素只模糊渲染在其正背后的内容，给人一种透过宣纸的感觉，但屏幕上的其他部分并不会模糊。
> ![photo4](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/embrace_translucency_2x.png)

###清晰的呈现

清晰呈现是另一种在你的APP中来确保内容至上的途径。下面这些方法可以使得最重要的内容和功能都能清晰呈现并便于操作。

-  **大量使用留白。**      留白会让重要内容和功能更为突出、更易于理解。同时，留白还可以传达一种安静平和的感觉，这会让 app 看上去
更加专注和高效。
> ![pthot4](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/use_white_space_2x.png)

-  **用色彩简化界面。**   使用一种主题色——例如「便签」中的黄色——来突出重点，并巧妙地暗示其交互性。同时，这会给 app 带来一致性的视觉主题。内置的 app 使用了一系列纯净的系统颜色，而每一种颜色在深色浅色两种背景中看起来都很好。
> ![photo5](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/notes_color_2x.png)

-  **使用系统字体以确保易读性。**    San Francisco（iOS系统字体）与动态字体（ Dynamic Type ）协同工作，能够自动调整字间
距和行高，使文本内容易于阅读，且在任意字号下都显示良好。无论你是使用系统字体还是自定义字体，请确保使用「动态字体」（Dynamic Type），这样在用户选择不同的字号时你的 app可以作出响应。
>![photo6](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/mail_message_fonts_2x.png)


-  **采用无边框按钮。**      默认情况下，iOS所有的条栏按钮都没有边框。无边框按钮会在按钮的内容区域内使用情境、颜色和一个动作导向的标题来暗示其交互性。如果合适，还可以通过显示纤细的边框或者浅色背景来让按钮更加突出。
>![photo7](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/contact_card_2x.png)


###纵深传达

iOS会在不同的分层界面（layers）上显示内容，这些包含层次和位置的分层界面能帮助用户理解界面对象之间的关系。

-  在一个支持3D Touch的设备上，peek，pop和快速手势给了用户在不失去上下文的情况下能使用重要的功能。

(*译者按，peek指轻触，pop指长压，上下文指的是在当前应用里*)
>![photo8](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/webview_peek-30_2x.png)

-  通过在主屏幕之上浮现一个半透明背景，来将文件夹中的内容和屏幕上其他部分区别开来。
>![photo9](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/folder_2x.png)

  