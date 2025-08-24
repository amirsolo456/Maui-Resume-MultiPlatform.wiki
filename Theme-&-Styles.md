<div dir="rtl">

# Theme & Styles

<!-- باکس نکته مهم -->
<div style="border:2px solid #f39c12; background-color:#fff3e0; padding:15px; border-radius:8px; margin:10px 0;">
  <h2>⚠️ نکته مهم: ترتیب ResourceDictionary</h2>
  <ul>
    <li>در MAUI کلاس App.xaml، وقتی ResourceDictionary ها لود میشن، ترتیب اهمیت داره:</li>
    <ul>
      <li>Colors باید <strong>قبل از</strong> Styles  لود بشه همچنین هر فایل دیگه ای هم که خودتون ساختید این نکته رو رعایت کنید .</li>
      <li>اگر ترتیب اشتباه باشه، ارور <code>StaticResource not found for key Primary</code> دریافت می‌کنیم.</li>
    </ul>
  </ul>

<div dir="ltr">



```xaml

<?xml version = "1.0" encoding = "UTF-8" ?>
<Application xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:Resume.Maui"
             x:Class="Resume.Maui.App">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="Resources/Styles/Colors.xaml" />
                <ResourceDictionary Source="Resources/Themes/Default.xaml" />
                <ResourceDictionary Source="Resources/Styles/Styles.xaml" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>


```

</div>
</div>

<!-- باکس لینک به Discussions -->
<div style="border:2px solid #3498db; background-color:#e8f6ff; padding:15px; border-radius:8px; margin:10px 0;">
  <h2>💬 لینک به Discussions</h2>
  <p>برای ثبت تجربه‌های جدید یا بحث درباره مشکلات تم، از <a href="https://github.com/amirsolo456/Maui-Resume-MultiPlatform/discussions/1">Discussion Notes</a> استفاده کنید.</p>
</div>

<!-- باکس نکات اضافی -->
<div style="border:2px solid #2ecc71; background-color:#e8fff2; padding:15px; border-radius:8px; margin:10px 0;">
  <h2>📌 نکات اضافی</h2>
  <ul>
    <li>DynamicResource می‌تونه جایگزین StaticResource بشه اگر ترتیب لود مشکل ایجاد کرد.</li>
    <li>همیشه Build Action فایل‌ها باید <strong>MauiXaml</strong> باشه.</li>
  </ul>
</div>

</div>
