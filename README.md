# Huzurnâme duyuruları

Bu dosya ve örnek metin duyuru olarak görünmez. Uygulama yalnızca `duyurular.json` dosyasını okur.

1. Telefonda GitHub hesabını aç ve [duyuru düzenleme sayfasına](https://github.com/hak-ctrl/huzurname-duyurular/edit/main/duyurular.json) git.
2. Aşağıdaki örneği kullanarak tarihleri ve duyuruyu yaz. `from` ilk gün, `to` son gün. Duyurunun aynı gün bitmesi için iki tarihi de aynı yaz. `tr` Türkçe, `en` İngilizce. Her metin en fazla 180 karakter olabilir.
3. **Commit changes** düğmesine dokun ve değişikliği `main` dalına kaydet. Uygulama ana sayfada iki dakikada bir kontrol eder. GitHub önbelleği eklendiğinde yayının görünmesi birkaç dakika sürebilir.

```json
{
  "version": 1,
  "announcements": [
    {
      "from": "2026-12-01",
      "to": "2026-12-01",
      "tr": "Huzurlu bir gün dileriz.",
      "en": "Wishing you a peaceful day."
    }
  ]
}
```

Duyuruyu sona erdirmek için tarihini düzenle. Bütün duyuruları kaldırmak için `"announcements": []` kullan. Bu depo herkese açıktır ve yalnızca yayımlanacak metinler içindir.
