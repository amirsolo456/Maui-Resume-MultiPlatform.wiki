<div dir="rtl">
#Theme & Styles

این صفحه مربوط به تجربه‌ها و نکات مربوط به **تم و استایل‌ها** در پروژه Resume.Maui هست.

## نکته مهم: ترتیب ResourceDictionary
در MAUI، وقتی ResourceDictionary ها لود میشن، ترتیب اهمیت داره:

- Colors باید **قبل از** Styles لود بشه.
- اگر ترتیب اشتباه باشه، ارور `StaticResource not found for key Primary` دریافت می‌کنیم.
<div dir="ltr">

```xml
<ResourceDictionary.MergedDictionaries>
    <ResourceDictionary Source="Resources/Styles/Colors.xaml" />
    <ResourceDictionary Source="Resources/Styles/Styles.xaml" />
</ResourceDictionary.MergedDictionaries>

```
</div>
---


### 🔹 نکته‌ها درباره لینک به Discussions

- توی هر صفحه Wiki می‌تونی یک بخش **“لینک به Discussions”** بذاری.  
- لینک مستقیم بده به تب Discussions ریپو.  
- اینطوری هر کسی که Wiki می‌خونه، می‌تونه راحت تجربه‌ها یا نکات جدید رو اونجا ثبت کنه.  

---

اگر بخوای، می‌تونم **همین متن رو آماده کنم برای Paste کردن توی Wiki** و صفحه Theme & Styles ساخته بشه.  
میخوای انجام بدیم؟
لینک به Discussions

برای ثبت تجربه‌های جدید یا بحث درباره مشکلات تم، از [Discussion Notes](https://github.com/amirsolo456/Maui-Resume-MultiPlatform/discussions)
 استفاده کنید.

نکات اضافی

DynamicResource می‌تونه جایگزین StaticResource بشه اگر ترتیب لود مشکل ایجاد کرد.

همیشه Build Action فایل‌ها باید MauiXaml باشه.
</div>