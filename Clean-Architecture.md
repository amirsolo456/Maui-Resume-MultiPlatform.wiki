
<div dir="rtl">


## 🔹 رجیستر سرویس‌ها در Clean Architecture بدون رفرنس مستقیم Web → Infrastructure

<p align=center>
 در معماری تمیز،  لایه Web نباید مستقیماً به Infrastructure رفرنس
   داشته باشد.   با این روش می‌توان سرویس‌ها و DbContext را در DI
   رجیستر کرد بدون اینکه Web کلاس‌های زیرساخت را ببیند.
</p>



## 1️⃣ تعریف Interface ماژول در Application

<div dir="ltr">

```csharp
// Resume.Application/Common/IModule.cs
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace Resume.Application.Common
{
    public interface IModule
    {
        void Register(IServiceCollection services, IConfiguration configuration);
    }
}

```
</div>

هر ماژولی که می‌خواهد سرویس‌ها را رجیستر کند، باید این Interface را پیاده‌سازی کند.

---

## 2️⃣ پیاده‌سازی ماژول در Infrastructure

<div dir="ltr">

```csharp
// Resume.Infrastructure/InfrastructureModule.cs
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Resume.Application.Common;
using Resume.Application.Interfaces;
using Resume.Infrastructure.Data;
using Resume.Infrastructure.Services;

namespace Resume.Infrastructure
{
    public class InfrastructureModule : IModule
    {
        public void Register(IServiceCollection services, IConfiguration configuration)
        {
            services.AddDbContext<ResumeDbContext>(options =>
                options.UseSqlServer(configuration.GetConnectionString("DefaultConnection")));

            services.AddScoped<IEducationService, EducationService>();
            services.AddScoped<IPersonService, PersonService>();
            services.AddScoped<IProjectService, ProjectService>();

            services.AddScoped<IResumeDbContext>(provider =>
                provider.GetRequiredService<ResumeDbContext>());
        }
    }
}


```
</div>

این کلاس تمام سرویس‌های زیرساخت را رجیستر می‌کند، بدون اینکه Web آنها را بداند.

---

## 3️⃣ Extension Method برای Load ماژول‌ها با Reflection

<div dir="ltr">

```csharp
// Resume.Application/Common/ServiceCollectionExtensions.cs
using System.Reflection;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace Resume.Application.Common
{
    public static class ServiceCollectionExtensions
    {
        public static void RegisterModulesByName(this IServiceCollection services, IConfiguration configuration, params string[] assemblyNames)
        {
            var assemblies = assemblyNames.Select(Assembly.Load).ToArray();

            var moduleType = typeof(IModule);

            var modules = assemblies
                .SelectMany(a => a.GetTypes())
                .Where(t => !t.IsAbstract && moduleType.IsAssignableFrom(t))
                .Select(t => (IModule)Activator.CreateInstance(t)!);

            foreach (var module in modules)
                module.Register(services, configuration);
        }
    }
}


```
</div>

## 4️⃣ تنظیم Web برای Load ماژول

<div dir="ltr">

```csharp
using Resume.Application.Common;

var builder = WebApplication.CreateBuilder(args);

// رجیستر سرویس‌های Application
builder.Services.AddApplicationServices();

// Load و رجیستر ماژول‌های Infrastructure از DLL
builder.Services.RegisterModulesByName(builder.Configuration, "Resume.Infrastructure");

builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();


```
</div>

* ⚠️ توجه: "Resume.Infrastructure" باید اسم Assembly پروژه Infrastructure باشد و DLL آن کنار خروجی Web کپی شود.

---

## 5️⃣ کپی DLL کنار خروجی Web

* در Resume.Web.csproj اضافه کنید:

<div dir="ltr">

```xaml
<ItemGroup>
  <ProjectReference Include="..\Resume.Infrastructure\Resume.Infrastructure.csproj"
                    ReferenceOutputAssembly="false"
                    OutputItemType="Content"
                    CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>

```
</div>

* ReferenceOutputAssembly="false" → Web DLL Infrastructure را نمی‌بیند و کامپایل نمی‌شود
* CopyToOutputDirectory="PreserveNewest" → DLL کنار خروجی Web قرار می‌گیرد و Reflection می‌تواند آن را Load کند

---

## 6️⃣ تزریق سرویس‌ها در Controller

<div dir="ltr">

```csharp
using Microsoft.AspNetCore.Mvc;
using Resume.Application.Interfaces;

namespace Resume.Web.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class EducationController : ControllerBase
    {
        private readonly IEducationService _service;

        public EducationController(IEducationService service) => _service = service;

        [HttpGet]
        public async Task<IActionResult> GetAll() => Ok(await _service.GetAllAsync());
    }
}


```
</div>

در معماری تمیز، لایه Web نباید مستقیماً به Infrastructure رفرنس داشته باشد.
با این روش می‌توان سرویس‌ها و DbContext را در DI رجیستر کرد بدون اینکه Web کلاس‌های زیرساخت را ببیند.

===============================================================================

## ✅ نتیجه

* Web هیچ رفرنس مستقیم به Infrastructure ندارد

* Infrastructure تمام سرویس‌ها و DbContext را رجیستر می‌کند

* Controllerها به راحتی Interfaceها را تزریق می‌گیرند

* DI کاملاً ماژولار و تمیز باقی می‌ماند

</div>