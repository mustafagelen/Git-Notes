🧠 Git Nedir? (Basit Bir Örnekle)

Diyelim ki 3 arkadaş bir kitap yazıyorsunuz ve herkes farklı bir bölümü üstlenmiş durumda:

🧑‍💼 1. arkadaş savaş öncesi dönemi ve betimlemeleri,

🧑‍🎤 sen savaşın ortasındaki atmosferi ve kayıpları,

🧑‍🚀 3. arkadaş ise savaşın sonucunu yazıyor.

Eğer aynı dosyada aynı anda yazmaya kalkarsanız, yazdıklarınız karışabilir veya birinizin yaptığı değişiklik diğeri tarafından ezilebilir.
İşte Git, bu karışıklığı önleyen bir sistemdir.
Her yazar (developer) kendi alanında çalışır, değişiklikler takip edilir ve en sonunda hepsi birleştirilir (merge).
Böylece hem daha hızlı çalışır hem de hiçbir veri kaybolmaz.


⚙️ Dosya Oluşturma

Linux / macOS:
touch itemone.txt itemtwo.txt

Windows PowerShell:
New-Item -Name "itemone.txt" -ItemType File
New-Item -Path "test1.txt", "test2.txt" -ItemType File


🔹 Aşama 1: Değişiklikleri Stage’e Alma
Stage = Commit öncesi bekleme alanı (değişikliklerin hazırlanma bölgesi)

git add .                  # Tüm değişiklikleri stage’e alır
git add itemone.txt        # Sadece belirtilen dosyayı stage’e alır
git rm --cached itemone.txt # Stage’den çıkarır
git rm --cached -r .       # Tüm stage’i temizler

🔹 Aşama 2: Commit Atmak
Commit = Kaydedilmiş sürüm

git commit -m "first-commit"

Ek olarak 
Eğer yanlışlıkla commit ekranında (Vim) mahsur kalırsan:
Esc → :q! → Enter

🔹 Aşama 3: Commit’leri Görüntüleme

git log               # Detaylı commit geçmişi
git log --oneline     # Kısa ve özet commit listesi

🔸 .gitignore Nedir?
Proje içinde dışarıya çıkmasını istemediğin dosyaları gizler:
örneğin API key, node_modules, .env gibi.

Hazır şablon oluşturmak için:
🔗 gitignore.io

🌿 Branch İşlemleri
git branch MG-1             # Yeni branch oluşturur
git checkout MG-1           # O branch’e geçer
git switch MG-1             # Alternatif geçiş komutu
git branch                  # Mevcut branch’leri listeler
git checkout -b new-branch  # Oluşturup branche geçer
git branch -d KU-1          # Branchi siler 

🔁 Merge (Birleştirme)

git switch main
git merge MG-1 -m "MG-1 birleştirildi"

📊 Farkları Görmek

git diff

---- soldaki sürümden çıkarılan satır
++++ eklenen yeni satır
Önceki commitlerle farkı görmek için
Artılar ve eksiler kaldırıldı eklendi olarak değil önceki sonraki olarak değerlendirilmeli(before/after)

🧩 Checkout ve Restore

git switch main          # Ana branch’e geçer
git checkout HEAD~2      # 2 commit öncesine gider
git restore filename     # Dosyayı son haline döndürür

🔃 Rebase Nedir?
Rebase, bir branch’in commit geçmişini başka bir branch’in sonuna taşıyarak,
tarihi “yeniden yazma” işlemidir.
Örneğin feature/login branch’ini main’in son haline taşımak:

git switch feature/login
git rebase main

Dikkat main branchinde bu komutu çalıştırmayın!!

☁️ Push ve Remote İşlemleri

git push -u origin main
git push → Değişiklikleri uzak (remote) depoya yollar.

-u origin main → Git’e “default remote = origin, branch = main” bilgisini kaydeder.
Sonrasında sadece git push yazmak yeterli olur.

📥 Clone Nedir?
git clone https://github.com/kullanici/proje.git
Bu komut, uzak bir GitHub reposunu bilgisayarına birebir kopyalar.

İnternette gördüğün bir kitabın PDF’ini kendi bilgisayarına indirip
üzerinde notlar alabilmek gibi düşünebiliriz.
