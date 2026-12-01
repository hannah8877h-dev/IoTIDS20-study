# data/ — where the IoTID20 dataset goes

**English:** This folder is the default data location for the notebook. The IoTID20 dataset
is **not redistributed** here (IEEE DataPort terms). Download it from
[IEEE DataPort](https://ieee-dataport.org/open-access/iot-network-intrusion-dataset)
(free account required), extract the archive, and put the flow **CSV files** directly in
this folder — or leave them anywhere and point the environment variable `IOTID20_PATH`
to that folder instead. The notebook reads `data/` next to itself by default, then falls
back to `data/` in the parent directory, then to `IOTID20_PATH`. A demo mode (synthetic
IoTID20-like data) lets you smoke-test the whole pipeline without the real dataset.

---

**فارسی:** این پوشه محل پیش‌فرض بارگذاری داده در نوت‌بوک است. دیتاست IoTID20 به‌دلیل
شرایط IEEE DataPort در این مخزن **توزیع نمی‌شود**. آن را از
[IEEE DataPort](https://ieee-dataport.org/open-access/iot-network-intrusion-dataset)
دریافت کنید (حساب رایگان لازم است)، آرشیو را باز کنید و فایل‌های **CSV جریان** را مستقیماً
داخل همین پوشه بگذارید — یا فایل‌ها را هر جای سیستم نگه دارید و متغیر محیطی
`IOTID20_PATH` را به آن پوشه اشاره دهید. نوت‌بوک به‌طور پیش‌فرض `data/` کنار خودش را
می‌خواند، سپس `data/` پوشهٔ والد و در نهایت `IOTID20_PATH`. حالت DEMO (دیتاست
سنتزی شبیه IoTID20) امکان تست کل پایپ‌لاین را بدون دادهٔ واقعی فراهم می‌کند.
