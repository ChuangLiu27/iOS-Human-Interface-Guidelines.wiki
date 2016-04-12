Welcome to the iOS-Human-Interface-Guidelines wiki!
* 我的翻译方式是直接翻译原文，在相应的位置插上图片，有需要的同学可以点击下面的链接，阅读该篇文档的英文版

A [link]（https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/index.html#//apple_ref/doc/uid/TP40006556-CH66-SW1).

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


> #  1.1 Designing for iOS
> ##  iOS embodies the following themes:
 
> - **Deference.** The UI helps people understand and interact with the content, but never competes with it.
> - **Clarity.** Text is legible at every size, icons are precise and lucid, adornments are subtle and appropriate, and a sharpened focus on functionality motivates the design.
> - **Depth.** Visual layers and realistic motion impart vitality and heighten people’s delight and understanding.

> ![photo 1](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/weather_app_7_2x.png)

>Whether you’re redesigning an older app or creating a new one, consider approaching the job in this way:

> - First, look past the UI to the app’s core functionality and affirm its relevance.
> - Next, use the themes of iOS to inform the design of the UI and the user experience. Add details and embellishments with care and never gratuitously.
> - Finally, be sure to design your UI to adapt to various devices and modes so that users can enjoy your app in as many contexts as possible.
>Throughout the process, be prepared to defy precedent, question assumptions, and let a focus on content and functionality motivate every design decision.
 
# 1.1为iOS而设计
## iOS体现了以下主旨:

- **依从性（Deference）.** 用户界面帮助人们理解和交互内容，而非与内容冲突 。
- **清晰性（Clarity）.** 每种字号下都易读的文本，准确易懂的图标，巧妙恰当的装饰，以及积极关注功能而驱动的设计。
- **纵深性（Depth）.**  视觉上的分层和逼真的动作使iOS更有活力，同时加深了用户的愉悦感和理解程度。

无论你是重新设计一个现有的app，还是创造一个全新的app，考虑以下方式来完成你的目标：
- 1、首先，回顾过去UI对应于应用程序的核心功能，并确认其相关性
- 2、接着，基于iOS主旨（依从、清晰、纵深）来提升UI设计和用户体验。仔细且必要地添加细节和修饰。
- 3、最后，确保你所设计的UI可以适应各类的设备和模式，让用户能在尽可能多的平台上使用你的APP。

践行以上步骤时，时刻准备着挑战先例、质疑假设，并且让内容和功能来驱动每一次设计的决定。（*译者按：先例和假设在这里的意思都是陈旧的，文中用意是鼓励设计人员突破成规*）
> ##Defer to Content

> Although a crisp, beautiful UI and fluid motion are highlights of the iOS experience, the user’s content is at its heart.

> Here are some ways to make sure that your designs elevate functionality and defer to the user’s content.
> ![photo2](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/weather_focus_2x.png)

> Take advantage of the whole screen. Weather is a great example of this approach: The beautiful, full-screen depiction of a location’s current weather instantly conveys the most important information, with room to spare for hourly data.（配上图）

> ![photo3](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/restrain_visual_indicators_2x.png)

> Reconsider visual indicators of physicality and realism. Bezels, gradients, and drop shadows sometimes lead to heavier UI elements that can overpower or compete with the content. Instead, focus on the content and let the UI play a supporting role.（配上图）

> ![photo4](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/Art/embrace_translucency_2x.png)

> Let translucent UI elements hint at the content behind them. Translucent elements—such as Control Center—provide context, help users see that more content is available, and can signal transience. In iOS, a translucent element blurs only the content directly behind it—giving the impression of looking through rice paper—it doesn’t blur the rest of the screen.（配上图）