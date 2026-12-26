# DKawaz + Huda Hosts

**تطوير: Al-Kawaz**

هوستان لبرنامج E2iPlayer على أجهزة Enigma2.

## المتطلبات

- جهاز Enigma2 بصورة تعمل بـ Python 3
- برنامج E2iPlayer (IPTVPlayer) منصب مسبقاً

## التثبيت

عن طريق التلنت:

```bash
wget -O /tmp/kawazhosts.ipk "https://raw.githubusercontent.com/abdulla-ahmed/host-huda-and-dkawaz/main/enigma2-plugin-extensions-kawazhosts_1.1_all.ipk" && opkg install --force-reinstall /tmp/kawazhosts.ipk && init 4 && sleep 5 && init 3
```

الأمر ينزّل الحزمة ويثبتها ثم يعيد تشغيل الواجهة (بدون ريبوت).

## DKawaz

يعرض أقسام الأفلام والمسلسلات والبث المباشر وكل المحتوى، ويعمل مع بلكن **Cinemana Librarian**.

| الملف | المكان |
|---|---|
| الروابط | `/media/hdd/cinemana/links.txt` |
| البوسترات | `/media/hdd/cinemana/posters` |

صيغة السطر:

```
الاسم,الوصف,النوع,الرابط
```

النوع: `Movie` أو `Series` أو `Live`. وللمسلسلات يكتب الاسم بهذا الشكل: `اسم المسلسل : الحلقة (1)`

## Huda

يعرض المسلسلات، ويولّد 30 حلقة من رابط واحد، ويلوّن الحلقات التي تمت مشاهدتها بالرمادي.

| الملف | المكان |
|---|---|
| الروابط | `/media/hdd/IPTVCache/bonds.txt` |
| البوسترات | `/media/hdd/IPTVCache/posters` |

صيغة السطر:

```
الاسم,الوصف,النوع,الرابط
```

يجب أن يحتوي الرابط على رقم الحلقة بصيغة `EP001`، والهوست يغيّر الرقم من 001 إلى 030.

## حذف الهوستين

```bash
opkg remove enigma2-plugin-extensions-kawazhosts && init 4 && sleep 5 && init 3
```

ملفات الروابط والبوسترات لا تُحذف.
