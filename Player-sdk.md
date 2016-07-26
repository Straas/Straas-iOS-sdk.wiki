# iOS StraaSSDK
iOS StraaSSDK is a player library for iOS platform made by straas.io corp.

## Installation

First, add StraaSSDK into your Xcode project
<br>![Imgur](http://i.imgur.com/ul4NFk9.png)
<br>don't forget check **Copy items if needed** when you add our SDK into your project<br><br>
Second, since we use cocoapods to manage framework dependency,
you should use [cocoapods](https://cocoapods.org/) to add [KVOController](https://github.com/facebook/KVOController) and [CocoaLumberjack/Swift](https://github.com/CocoaLumberjack/CocoaLumberjack) into your podfile.
for example:

```ruby
#target to the scheme which will use StraaSSDK
target 'AppUseStraaSSDK' do
  # donnot forget to add use_frameworks!
  use_frameworks!

  # add the following framework into Podfile
  pod 'KVOController', '~>1.1'
  pod 'CocoaLumberjack/Swift', '~>2.3.0'

  # add other framework you may need to use
  pod 'someoFrameworks' ...
end
```
after all this steps, check your General project setting would like
![Imgur](https://i.imgur.com/jUyQI5P.png)
<br>Great! you have finished all the installations! You can use our SDK now.

## Getting started
iOS StraaSSDK is quiet simple to be used. We have implement the basic
**STSSDKPlayerView**, which include the basic function a player should have,
like play, puase, seek, and replay. You should just set the **STSSDKPlayerViewDelegate**
in the ViewController you want to contain **STSSDKPlayerView**. implement the following callback
```objective-c
- (void)playerViewStartPlaying:(STSSDKPlayerView * _Nonnull)playerView;
- (void)playerView:(STSSDKPlayerView * _Nonnull)playerView onBuffering:(BOOL)buffering;
- (void)playerViewDidPlayToEnd:(STSSDKPlayerView * _Nonnull)playerView;
- (void)playerViewPaused:(STSSDKPlayerView * _Nonnull)playerView;
- (void)playerViewOnError:(STSSDKPlayerView * _Nonnull)playerView;
```
and then, call the method in STSSDKPlayerView
```objective-c
/***
streamURL is the URL you want to play, usually is m3u8.playlist
accountId is the StraaS CMS account id we provide to you.
videoId is the videoId you set in StraaS CMS.
videoName is the videoName you set in StraaS CMS.
***/
- (void)loadStreamURL:(NSURL * _Nonnull)streamURL
            accountId:(NSString * _Nonnull)accountId
              videoId:(NSString * _Nonnull)videoId
            videoName:(NSString * _Nonnull)videoName;
```
if you set the wrong accountId, videoId, or videoName, Logs may not
be sent to our server correctly. Please check that all of the input data is correct.

## Example
```objective-c
//This ViewController would conform PlayerViewDelegate
@interface ViewController ()<PlayerViewDelegate>
//Assume you have linked playerView to your nib
@property (weak, nonatomic) IBOutlet STSSDKPlayerView *playerView;
@end

@implementation ViewController

- (void)viewDidLoad {
  [super viewDidLoad];
    //set delegate to the viewController who would implement the
    self.playerView.delegate = self;
    NSURL * urlYouWantToPlay = [NSURL URLWithString:@"http://devimages.apple.com/iphone/samples/bipbop/bipbopall.m3u8"];
    //Redmine: before you called this method, you should get your accountId, videoId, videoName from our cms server, or the logs could be lost. learn more: https://straas.github.io/web-document/
    [self.playerView loadStreamURL:urlYouWantToPlay
                         accountId:@"accountId"
                           videoId:@"videoId"
                         videoName:@"videoName"];
}

#pragma mark - PlayerViewDelegate
- (void)playerViewStartPlaying:(STSSDKPlayerView *)playerView {
    //as soon as playerView start playing, this method would be called.
}

- (void)playerView:(STSSDKPlayerView *)playerView onBuffering:(BOOL)buffering {
    //as playerView is getting buffering or nearly ready to play, this method would get called.
    //when buffering = true, means video cannot play right now, vice versa.
}

- (void)playerViewDidPlayToEnd:(STSSDKPlayerView *)playerView {
    //as playerView did play current video to the end, this method would be called.
}

- (void)playerViewPaused:(STSSDKPlayerView *)playerView {
    //as playerView did pause, this method would be called.
}

- (void)playerViewOnError:(STSSDKPlayerView *)playerView {
    //as something error occurred to playerView, this method would be called.
}

```
## Support
Please contact to [StraaS.io](https://straas.io/)
