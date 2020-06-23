## SkinBeautifyFilter
Streaming module is able to smooth and whitening faces on video.
For beautifying skin, you can use the class `STSSkinBeautifyFilter` or create your own filter, and then set it on property `GPUImageFilterGroup *filterGroup` in `STSStreamingManager.h`.

This is an example of initializing a proper `STSSkinBeautifyFilter` and `GPUImageFilterGroup`.
```
// STSStreamingViewController.m
self.skinBeautifyFilter = [STSSkinBeautifyFilter filter];

GPUImageFilterGroup *filterGroup = [[GPUImageFilterGroup alloc] init];
[filterGroup addFilter:self.skinBeautifyFilter];
[filterGroup setInitialFilters:@[self.skinBeautifyFilter]];
[filterGroup setTerminalFilter:self.skinBeautifyFilter];
self.skinBeautifyFilterGroup = filterGroup;
```