<img src=".github/banner.jpg" alt="Sehatku spelled out in a blister pack, one letter per pocket: sehat means healthy, ku means my" width="100%">

# Sehatku

*Sehat* is healthy, *-ku* is my. Sehatku is a health services app in Flutter with its main screens designed: login and sign up, promo cards, a product list, check-up packages, a profile and a side drawer. The interface is in Indonesian, so here is a phrasebook:

| On screen | In English | Where you meet it |
|---|---|---|
| Selamat Datang | Welcome | Login and sign up, with field validation |
| Selengkapnya, Daftar Tes, Track | Read more, Book a test, Track | Promo cards on the home page |
| Alat Kesehatan, Layanan Kesehatan | Health equipment, Health services | Tabs above the products |
| Satuan, Paket Pemeriksaan | Single tests, Check-up packages | Tabs above the packages |
| Profil Saya, Simpan Profil | My profile, Save profile | The profile form |
| Pengaturan, Keluar | Settings, Log out | The side drawer |

`flutter pub get` and `flutter run` start it. Underneath are `flutter_bloc`, `get_it` and `dartz`, split into data, domain and presentation.

**It is a UI build, so far.** The ten products are sample data in `lib/assets/json/product.json`. Login posts to the reqres.in demo API and then opens the home page without checking the answer. Sign up, the promo buttons and saving a profile are not connected yet, and the tabs don't filter the list.
