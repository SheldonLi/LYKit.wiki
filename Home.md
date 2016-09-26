NSString+LYDateTool字符串的时间处理工具
```
/**获取当前时间*/
+ (NSString *)ly_currentDate;
/**获取当前时间戳*/
+ (NSString *)ly_getCurrentTimestamp;
/**与当前时间比较*/
+ (NSString *)ly_compareCurrentTime:(NSString *)compareDate;
/**根据时间戳返回需要的日期*/
+ (NSString *)ly_getDateStringFromLongString:(NSString *)longDateString;
/**根据返回时间戳处理*/
+ (NSString *)ly_prettyTimeToNow:(NSString *)compareTime;
/**根据生日年月日计算星座*/
+ (NSString *)ly_getConstellationStrFromDate:(NSString *)birthday;
/**根据生日计算年龄*/
+ (NSString *)ly_getAgeStrFromBirthday:(NSString *)birthday;
```

NSString+Predicate字符串正则判断工具
```
/**判断是否为手机号*/
+ (BOOL)ly_validateMobile:(NSString *)mobile;
/**判断是否满足密码限制（数字+字母）*/
+ (BOOL)ly_validatePassword:(NSString *)password;
/**判断是否为电子邮箱*/
+ (BOOL)ly_validateEmail:(NSString *)email;
/**判断是否为二代身份证格式*/
+ (BOOL)ly_validateIdentityCard:(NSString *)identityCard;
/* 判断是否含有emoji表 */    
+ (BOOL)ly_isContainsEmoji:(NSString *)string;
```

NSString+LY字符串处理其他工具
```
/**前3后4中间以*拼接,返回处理好的字符串*/
+ (NSString *)ly_middelFourStarNumber:(NSString *)number;
/**去除空格和换行符后的string*/
+ (NSString *)ly_removeWhitesetAndEnter:(NSString *)string;
/**获取字符串size*/
+ (CGSize)ly_sizeForString:(NSString *)string font:(UIFont *)font maxSize:(CGSize)maxSize;
```

UIImage+LY为UIImage的处理工具
```
/**返回的图片拉伸不变形*/
+ (UIImage *)ly_resizableImage:(NSString *)imageName;
/**将颜色合成图片*/
+ (UIImage *)ly_imageWithColor:(UIColor *)color;
/**图片截取处理*/
+ (UIImage *)ly_rotateImage:(UIImage *)image;
```

LYToast自定义弹出框控件
```
/**弹出toast提示框*/
+ (void)showTips:(NSString *)tips;
+ (void)showTips:(NSString *)tips position:(UWToastPositionType)position;
+ (void)showTips:(NSString *)tips delay:(NSTimeInterval)time;
+ (void)showTips:(NSString *)tips delay:(NSTimeInterval)time position:(UWToastPositionType)position;
/**导航栏下弹出提示语*/
+ (void)showMessage:(NSString *)message
     controller:(UIViewController *)controller;
```

LYPopViewController 为淡入淡出控制器，默认背景alpha为0.5，在屏幕中央出现
```
LYPopViewController *popViewController = [[LYPopViewController alloc] init];
// 设置mainPopView
popViewController.mainPopView = view;
//  处理回调
popViewController.chooseCompleteBlock = ^(id touch){
    NSLog(@"%@",touch);
};
//  弹出控制器
[self.navigationController pushViewController:popViewController animated:YES];
```