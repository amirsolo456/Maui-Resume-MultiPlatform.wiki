<div dir="rtl">

# Shared Projects
وقتی شما میخواهید در پروژه ی `.Net Maui Multi-Project App` یه پروژه `Maui Class Library` بسازید .بعد از ساختن باید از پروژه اصلی Maui رفرنس بزنید به پروژه ی Shared ولی با خطا مواجه میشید!
شما باید خودتون .NetFramework Class Library رو از

<div dir="ltr">

```xaml
	<TargetFrameworks>net9.0-android;net9.0-ios;net9.0-maccatalyst</TargetFrameworks>
	<TargetFrameworks Condition="$([MSBuild]::IsOSPlatform('windows'))">$(TargetFrameworks);net9.0-windows10.0.19041.0</TargetFrameworks>
```
</div>

بسته به نسخه .net که استفاده میکنید تغیر بدید به:

<div dir="ltr">

```xaml
	<TargetFramework>net9.0</TargetFramework>
```

 </div>

همچنین این سورس هارو هم کامنت کنید:

<div dir="ltr">

```xaml

		<!--<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'ios'">15.0</SupportedOSPlatformVersion>
		<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'maccatalyst'">15.0</SupportedOSPlatformVersion>
		<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'android'">21.0</SupportedOSPlatformVersion>
		<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'windows'">10.0.17763.0</SupportedOSPlatformVersion>
		<TargetPlatformMinVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'windows'">10.0.17763.0</TargetPlatformMinVersion>
		<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'tizen'">6.5</SupportedOSPlatformVersion>-->

```

</div>

<!-- باکس نکات مهم -->
<div style="border:2px solid #f39c12; background-color:#fff3e0; padding:15px; border-radius:8px; margin:10px 0;">
  <h2>⚠️ نکات مهم</h2>
  <ul>
    <li>هنگام رفرنس کردن پروژه Shared، مطمئن شوید <strong>Target Framework</strong> همه پروژه‌ها هماهنگ باشه (مثلاً net9.0).</li>
    <li>Build Action فایل‌های XAML در Shared باید <strong>MauiXaml</strong> باشه.</li>
    <li>اگر ارور رخ داد، یک بار پوشه‌های <strong>bin</strong> و <strong>obj</strong> را پاک کرده و دوباره Build کنید.</li>
  </ul>
</div>

<!-- باکس لینک به Discussions -->
<div style="border:2px solid #3498db; background-color:#e8f6ff; padding:15px; border-radius:8px; margin:10px 0;">
  <h2>💬 لینک به Discussions</h2>
  <p>برای ثبت تجربه‌های جدید یا بحث درباره مشکلات رفرنس، از <a href="https://github.com/amirsolo456/Maui-Resume-MultiPlatform/discussions/2">Discussion Notes</a> استفاده کنید.</p>
</div>

<!-- باکس نکات اضافی -->
<div style="border:2px solid #2ecc71; background-color:#e8fff2; padding:15px; border-radius:8px; margin:10px 0;">
  <h2>📌 نکات اضافی</h2>
  <ul>
    <li>اگر پروژه Shared شامل منابع (Resources) هست، حتما مسیرها را بررسی کنید تا در پروژه اصلی قابل دسترسی باشند.</li>
    <li>برخی مشکلات رفرنس با Clean + Rebuild حل می‌شوند.</li>
  </ul>
</div>

</div>
