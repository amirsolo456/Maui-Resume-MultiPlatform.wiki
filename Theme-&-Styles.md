<div dir="rtl">

# Theme & Styles

<!-- باکس نکته مهم -->
<div style="border:2px solid #f39c12; background-color:#fff3e0; padding:15px; border-radius:8px; margin:10px 0;">
  <h2>⚠️ نکته مهم: ترتیب ResourceDictionary</h2>
  <ul>
    <li>در MAUI، وقتی ResourceDictionary ها لود میشن، ترتیب اهمیت داره:</li>
    <ul>
      <li>Colors باید <strong>قبل از</strong> Styles لود بشه.</li>
      <li>اگر ترتیب اشتباه باشه، ارور <code>StaticResource not found for key Primary</code> دریافت می‌کنیم.</li>
    </ul>
  </ul>

  <!-- کد XML با LTR -->
  <div dir="ltr" style="background-color:#f4f4f4; padding:10px; border-radius:5px; margin-top:10px;">
<pre>
<ResourceDictionary.MergedDictionaries>
    <ResourceDictionary Source="Resources/Styles/Colors.xaml" />
    <ResourceDictionary Source="Resources/Styles/Styles.xaml" />
</ResourceDictionary.MergedDictionaries>
</pre>
  </div>
</div>

<!-- باکس لینک به Discussions -->
<div style="border:2px solid #3498db; background-color:#e8f6ff; padding:15px; border-radius:8px; margin:10px 0;">
  <h2>💬 لینک به Discussions</h2>
  <p>برای ثبت تجربه‌های جدید یا بحث درباره مشکلات تم، از <a href="https://github.com/amirsolo456/Maui-Resume-MultiPlatform/discussions">Discussion Notes</a> استفاده کنید.</p>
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
