# راهنمای HTML Forms

جزوه‌ی خلاصه و کاربردی برای یادگیری فرم‌ها در HTML

## فهرست مطالب

1.  [تگ Form](#1-تگ-form)
2.  [تگ Input و انواع آن](#2-تگ-input-و-انواع-آن)
3.  [تگ Label](#3-تگ-label)
4.  [ویژگی‌های مهم Input](#4-ویژگیهای-مهم-input)
5.  [Textarea](#5-textarea)
6.  [Select و Option](#6-select-و-option)
7.  [Fieldset و Legend](#7-fieldset-و-legend)
8.  [تفاوت Disabled و Readonly](#8-تفاوت-disabled-و-readonly)
9.  [اعتبارسنجی فرم](#9-اعتبارسنجی-فرم-form-validation)
10. [Button](#10-button-در-فرم)
11. [مثال کامل فرم ثبت‌نام](#11-مثال-کامل-فرم-ثبتنام)
12. [نکات طلایی](#12-نکات-طلایی)
13. [تمرین‌ها](#13-تمرینها)

------------------------------------------------------------------------

## 1. تگ Form

تگ `<form>` ساختار اصلی فرم را ایجاد می‌کند. فیلدهایی که اطلاعات کاربر را
دریافت می‌کنند، معمولاً داخل این تگ قرار می‌گیرند.

``` html
<form action="/register" method="POST">
  <!-- Form elements -->
</form>
```

### ویژگی‌های مهم Form

**`action`**: آدرس مقصدی را مشخص می‌کند که اطلاعات فرم به آن ارسال
می‌شوند.

``` html
<form action="/register">
</form>
```

**`method`**: روش ارسال اطلاعات را مشخص می‌کند. دو مقدار رایج آن:

-   `GET`: داده‌ها را در URL قرار می‌دهد؛ مناسب جست‌وجو و دریافت اطلاعات.
-   `POST`: داده‌ها را در بدنه‌ی درخواست HTTP (Request Body) می‌فرستد؛
    مناسب ارسال اطلاعات.

``` html
<form action="/login" method="POST">
</form>
```

  -----------------------------------------------------------------------
  GET                                 POST
  ----------------------------------- -----------------------------------
  داده‌ها معمولاً در URL دیده می‌شوند.   داده‌ها در Request Body قرار
                                      می‌گیرند.

  برای جست‌وجو و دریافت اطلاعات مناسب  برای ارسال یا ایجاد/تغییر اطلاعات
  است.                                مناسب است.

  URL می‌تواند Bookmark یا به‌اشتراک    داده‌های فرم در URL نمایش داده
  گذاشته شود.                         نمی‌شوند.

  طول URL محدودیت‌هایی دارد.           محدودیت‌ها به سرور و پیکربندی آن
                                      بستگی دارند.
  -----------------------------------------------------------------------

> **نکته امنیتی:** استفاده از POST به‌تنهایی داده‌ها را رمزنگاری نمی‌کند.
> برای انتقال امن اطلاعات از HTTPS استفاده کن.

------------------------------------------------------------------------

## 2. تگ Input و انواع آن

تگ `<input>` برای دریافت انواع مختلف اطلاعات از کاربر استفاده می‌شود. نوع
فیلد با ویژگی `type` تعیین می‌شود.

### انواع پرکاربرد

**Text --- متن ساده**

``` html
<input type="text" name="username">
```

**Password --- رمز عبور**

``` html
<input type="password" name="password">
```

**Email --- آدرس ایمیل**

``` html
<input type="email" name="email">
```

مرورگر می‌تواند قالب کلی ایمیل را بررسی کند؛ اما این بررسی تضمین نمی‌کند
که آدرس واقعاً وجود دارد.

**Number --- عدد**

``` html
<input type="number" name="age" min="1" max="120">
```

**Tel --- شماره تلفن**

``` html
<input type="tel" name="phone">
```

**Date --- انتخاب تاریخ**

``` html
<input type="date" name="birthdate">
```

**Radio --- انتخاب یک گزینه از یک گروه**

``` html
<label>
  <input type="radio" name="gender" value="male">
  Male
</label>

<label>
  <input type="radio" name="gender" value="female">
  Female
</label>
```

برای قرار گرفتن Radioها در یک گروه، مقدار `name` آن‌ها باید یکسان باشد.
در هر گروه معمولاً فقط یک گزینه قابل انتخاب است.

**Checkbox --- انتخاب مستقل یک یا چند گزینه**

``` html
<label>
  <input type="checkbox" name="skills" value="html">
  HTML
</label>

<label>
  <input type="checkbox" name="skills" value="css">
  CSS
</label>
```

**File --- انتخاب فایل**

``` html
<input type="file" name="document">
```

برای ارسال فایل معمولاً باید فرم از `method="POST"` و
`enctype="multipart/form-data"` استفاده کند:

``` html
<form action="/upload" method="POST" enctype="multipart/form-data">
  <input type="file" name="document">
  <button type="submit">Upload</button>
</form>
```

**Submit --- ارسال فرم**

``` html
<input type="submit" value="Send">
```

**Reset --- بازگرداندن فیلدها به مقادیر اولیه**

``` html
<input type="reset" value="Reset">
```

------------------------------------------------------------------------

## 3. تگ Label

تگ `<label>` عنوان یا توضیح یک فیلد را مشخص می‌کند و دسترس‌پذیری فرم را
بهبود می‌دهد.

``` html
<label for="username">Username:</label>
<input type="text" id="username" name="username">
```

نکته‌ها:

-   مقدار `for` در Label باید با مقدار `id` فیلد مربوطه یکسان باشد.
-   با کلیک روی Label، فیلد مرتبط فعال یا انتخاب می‌شود.
-   استفاده از Label به کاربران صفحه‌خوان کمک می‌کند مفهوم فیلد را تشخیص
    دهند.

روش دیگر، قرار دادن Input داخل Label است:

``` html
<label>
  Email:
  <input type="email" name="email">
</label>
```

------------------------------------------------------------------------

## 4. ویژگی‌های مهم Input

  Attribute       کاربرد
  --------------- ------------------------------------------------------
  `name`          نام فیلد که هنگام ارسال فرم برای داده استفاده می‌شود.
  `id`            شناسه‌ی عنصر؛ باید در صفحه یکتا باشد.
  `value`         مقدار اولیه یا مقدار فیلد.
  `placeholder`   متن راهنمای داخل فیلد؛ جایگزین Label نیست.
  `required`      اجباری کردن وارد کردن مقدار.
  `disabled`      غیرفعال کردن فیلد؛ مقدار آن معمولاً ارسال نمی‌شود.
  `readonly`      جلوگیری از ویرایش مقدار؛ مقدار معمولاً ارسال می‌شود.
  `min`           حداقل مقدار مجاز برای ورودی‌های پشتیبانی‌شده.
  `max`           حداکثر مقدار مجاز برای ورودی‌های پشتیبانی‌شده.
  `minlength`     حداقل تعداد کاراکتر.
  `maxlength`     حداکثر تعداد کاراکتر.
  `checked`       انتخاب اولیه‌ی Radio یا Checkbox.
  `multiple`      اجازه‌ی انتخاب چند مقدار در ورودی‌های پشتیبانی‌شده.
  `autofocus`     درخواست فوکوس خودکار هنگام بارگذاری صفحه.
  `pattern`       تعیین الگوی مجاز با Regular Expression.

مثال ترکیبی:

``` html
<input
  type="text"
  id="username"
  name="username"
  placeholder="Enter username"
  minlength="3"
  maxlength="20"
  required
>
```

**نکته‌ی مهم:** برای ارسال مقدار یک فیلد، معمولاً باید ویژگی `name` داشته
باشد. `id` به‌تنهایی جای `name` را نمی‌گیرد.

------------------------------------------------------------------------

## 5. Textarea

از `<textarea>` برای دریافت متن‌های طولانی مانند پیام، توضیحات یا نظر
استفاده می‌شود.

``` html
<textarea
  name="message"
  rows="5"
  cols="30"
  placeholder="Write your message..."
></textarea>
```

-   `rows`: تعداد ردیف‌های قابل مشاهده.
-   `cols`: عرض تقریبی بر اساس تعداد کاراکتر.
-   مقدار اولیه‌ی Textarea بین تگ باز و بسته نوشته می‌شود، نه در ویژگی
    `value`.

``` html
<textarea name="message">متن اولیه</textarea>
```

------------------------------------------------------------------------

## 6. Select و Option

برای ساخت منوی کشویی (Dropdown) از `<select>` و برای تعریف گزینه‌ها از
`<option>` استفاده می‌شود.

``` html
<label for="country">Country:</label>

<select name="country" id="country">
  <option value="iran">Iran</option>
  <option value="germany">Germany</option>
  <option value="canada">Canada</option>
</select>
```

نکته‌ها:

-   `select`: منوی انتخاب را ایجاد می‌کند.
-   `option`: یک گزینه را تعریف می‌کند.
-   `selected`: یک گزینه را به‌صورت پیش‌فرض انتخاب می‌کند.
-   `multiple`: امکان انتخاب چند گزینه را فراهم می‌کند.

``` html
<select name="country" id="country">
  <option value="iran" selected>Iran</option>
  <option value="germany">Germany</option>
</select>
```

------------------------------------------------------------------------

## 7. Fieldset و Legend

از `<fieldset>` برای گروه‌بندی فیلدهای مرتبط استفاده می‌شود. تگ `<legend>`
عنوان آن گروه را مشخص می‌کند.

``` html
<fieldset>
  <legend>Personal Information</legend>

  <label for="name">Name:</label>
  <input type="text" id="name" name="name">

  <label for="email">Email:</label>
  <input type="email" id="email" name="email">
</fieldset>
```

این تگ‌ها به ساختار و دسترس‌پذیری فرم کمک می‌کنند.

------------------------------------------------------------------------

## 8. تفاوت Disabled و Readonly

هر دو ویژگی مانع ویرایش مستقیم مقدار فیلد توسط کاربر می‌شوند، اما رفتار
یکسانی ندارند.

  -----------------------------------------------------------------------
  `disabled`                          `readonly`
  ----------------------------------- -----------------------------------
  فیلد غیرفعال است.                   فیلد فقط خواندنی است.

  کاربر نمی‌تواند مقدار را تغییر دهد.  کاربر نمی‌تواند مقدار را تغییر دهد.

  معمولاً در ارسال فرم شرکت نمی‌کند.    مقدار آن در ارسال فرم شرکت می‌کند.

  معمولاً قابل Focus نیست.             معمولاً می‌تواند Focus شود.
  -----------------------------------------------------------------------

``` html
<input type="text" name="status" value="Inactive" disabled>

<input type="text" name="reference" value="ABC123" readonly>
```

------------------------------------------------------------------------

## 9. اعتبارسنجی فرم (Form Validation)

اعتبارسنجی یعنی بررسی اینکه اطلاعات واردشده با شرایط مورد انتظار مطابقت
دارند یا نه.

HTML اعتبارسنجی اولیه‌ای در مرورگر فراهم می‌کند.

``` html
<form>
  <input type="email" name="email" required>

  <input
    type="number"
    name="age"
    min="18"
    max="60"
  >

  <button type="submit">Submit</button>
</form>
```

ویژگی‌های مهم:

-   `required`: وارد کردن مقدار الزامی است.
-   `minlength`: حداقل تعداد کاراکتر.
-   `maxlength`: حداکثر تعداد کاراکتر.
-   `min`: حداقل مقدار.
-   `max`: حداکثر مقدار.
-   `pattern`: الگوی مجاز برای مقدار ورودی.

مثال `pattern`:

``` html
<input
  type="text"
  name="letters"
  pattern="[A-Za-z]+"
  title="Only English letters"
>
```

> **نکته امنیتی و فنی:** اعتبارسنجی HTML فقط در سمت مرورگر انجام می‌شود و
> قابل دور زدن است. همیشه داده‌ها را در سمت سرور نیز اعتبارسنجی کن.

------------------------------------------------------------------------

## 10. Button در فرم

تگ `<button>` برای ساخت دکمه استفاده می‌شود. سه نوع رایج آن:

``` html
<button type="submit">Submit</button>
<button type="reset">Reset</button>
<button type="button">Click Me</button>
```

-   `submit`: فرم را ارسال می‌کند.
-   `reset`: مقادیر فیلدها را به مقادیر اولیه برمی‌گرداند.
-   `button`: دکمه‌ی معمولی است و به‌تنهایی فرم را ارسال نمی‌کند.

**نکته:** اگر یک `<button>` داخل فرم باشد و `type` آن مشخص نشده باشد،
نوع پیش‌فرض آن معمولاً `submit` است. برای دکمه‌هایی که نباید فرم را ارسال
کنند، نوع را صریحاً `button` قرار بده.

------------------------------------------------------------------------

## 11. مثال کامل فرم ثبت‌نام

``` html
<form action="/register" method="POST">
  <fieldset>
    <legend>Registration Form</legend>

    <label for="username">Username:</label>
    <input
      type="text"
      id="username"
      name="username"
      required
      minlength="3"
    >

    <br><br>

    <label for="email">Email:</label>
    <input
      type="email"
      id="email"
      name="email"
      required
    >

    <br><br>

    <label for="password">Password:</label>
    <input
      type="password"
      id="password"
      name="password"
      required
      minlength="8"
    >

    <br><br>

    <p>Gender:</p>
    <label>
      <input type="radio" name="gender" value="male">
      Male
    </label>

    <label>
      <input type="radio" name="gender" value="female">
      Female
    </label>

    <br><br>

    <label for="country">Country:</label>
    <select name="country" id="country">
      <option value="iran">Iran</option>
      <option value="germany">Germany</option>
    </select>

    <br><br>

    <label>
      <input type="checkbox" name="terms" required>
      I accept the terms and conditions.
    </label>

    <br><br>

    <button type="submit">Register</button>
    <button type="reset">Reset</button>
  </fieldset>
</form>
```

**توجه:** این مثال ساختار HTML فرم را نشان می‌دهد. برای کارکرد واقعی
ارسال اطلاعات، باید در سمت سرور مسیر `/register` پیاده‌سازی شده باشد.

------------------------------------------------------------------------

## 12. نکات طلایی

-   `form` برای ساخت فرم استفاده می‌شود.
-   `action` آدرس مقصد ارسال اطلاعات است.
-   `method` روش ارسال اطلاعات را مشخص می‌کند.
-   `GET` داده‌ها را معمولاً در URL قرار می‌دهد.
-   `POST` داده‌ها را در Request Body قرار می‌دهد.
-   `name` برای ارسال مقدار فیلد به سرور مهم است.
-   `id` شناسه‌ی عنصر است و برای اتصال Label نیز کاربرد دارد.
-   Radioها با `name` یکسان در یک گروه قرار می‌گیرند.
-   Checkbox برای انتخاب مستقل یک یا چند گزینه مناسب است.
-   `required` فیلد را اجباری می‌کند.
-   `disabled` باعث می‌شود مقدار فیلد معمولاً ارسال نشود.
-   `readonly` مانع ویرایش می‌شود، اما مقدار فیلد ارسال می‌شود.
-   `textarea` برای متن‌های طولانی است.
-   `select` و `option` برای ساخت Dropdown هستند.
-   `fieldset` و `legend` برای گروه‌بندی فیلدها هستند.
-   `button type="submit"` فرم را ارسال می‌کند.
-   برای هر فیلد ورودی، Label واضح و مرتبط در نظر بگیر.
-   اعتبارسنجی سمت سرور را فراموش نکن.
-   برای ارسال امن اطلاعات از HTTPS استفاده کن.

------------------------------------------------------------------------

## 13. تمرین‌ها

برای تثبیت مطالب، این تمرین‌ها را بدون کپی کردن مثال‌ها انجام بده:

### تمرین ۱: فرم Login

-   فیلد Username
-   فیلد Password
-   دکمه‌ی Login
-   اجباری بودن هر دو فیلد

### تمرین ۲: فرم Registration

-   نام و نام خانوادگی
-   ایمیل
-   رمز عبور
-   تاریخ تولد
-   انتخاب جنسیت با Radio
-   انتخاب مهارت‌ها با Checkbox
-   انتخاب کشور با Select
-   پذیرش قوانین با Checkbox

### تمرین ۳: فرم Contact Us

-   نام
-   ایمیل
-   موضوع پیام
-   متن پیام با Textarea
-   دکمه‌ی ارسال

### چک‌لیست مرور

-   [ ] تفاوت GET و POST را توضیح می‌دهم.
-   [ ] کاربرد `action` و `method` را می‌دانم.
-   [ ] تفاوت `id` و `name` را می‌دانم.
-   [ ] تفاوت Radio و Checkbox را می‌دانم.
-   [ ] تفاوت `disabled` و `readonly` را می‌دانم.
-   [ ] می‌توانم با `select` و `textarea` کار کنم.
-   [ ] می‌توانم برای فیلدها Validation اولیه بنویسم.
-   [ ] می‌توانم یک فرم ثبت‌نام کامل بسازم.

------------------------------------------------------------------------

**پیشنهاد مطالعه:** ابتدا هر بخش را بخوان، سپس مثال آن را خودت تایپ و در
مرورگر اجرا کن. در پایان، تمرین‌ها را بدون نگاه کردن به جزوه انجام بده.
