# ⚔️ ArcaneSpire
### Java Nesne Yönelimli Oyun Motoru ve Çerçevesi

Java ile yazılmış, sağlam ve tamamen nesne yönelimli bir oyun geliştirme çerçevesi. Yüksek performanslı görüntüleme, yapılandırılmış varlık yönetimi ve modüler oyun durumları için tasarlanmıştır.

---

## ⚡ Genel Bakış
ArcaneSpire, oyun döngüsü yönetimi, fizik ve görselleştirmenin karmaşıklığını soyutlamak için tasarlanmış, özel olarak geliştirilmiş bir 2D oyun çerçevesidir. Sıkı Nesne Yönelimli Programlama (OOP) prensiplerini kullanarak, ArcaneSpire geliştiricilere varlıkları örneklemeleri, sahneleri yönetmeleri ve karmaşık oyun mantığını düşük seviyeli grafik uygulamalarına takılmadan ele almaları için zarif bir API sağlar.

---

## 🚀 Temel Özellikler
* **Deterministik Oyun Döngüsü:** Farklı donanımlarda tutarlı fizik hesaplamaları sağlayan, son derece optimize edilmiş bir işlem döngüsü/render döngüsü.
* **Varlık-Bileşen Benzeri Yapı:** Derin kalıtım ve polimorfizm içeren oyun nesnelerinin (`Player`, `Enemies`, `Projectiles`) saf OOP uygulaması.
* **Durum Yönetimi:** `StateManager` mimarisini kullanarak Ana Menü, Oyun İçi, Duraklat ve Oyun Bitti durumları arasında sorunsuz geçiş yapın.
* **Özel İşleme Hattı:** Java AWT/Swing veya JavaFX entegrasyonu aracılığıyla donanım hızlandırmalı 2B grafik işleme.
* **Olay ve Çarpışma Sistemleri:** Etkin AABB (Eksen Hizalı Sınır Kutusu) çarpışma tespiti ve özel olay dinleyicileri.

---

## 🏗️ Motor Mimarisi

```mermaid
classDiagram
    class GameEngine {
        +start()
        +stop()
        +tick()
        +render(Graphics g)
    }
    
    class StateManager {
        -currentState: GameState
        +setState(GameState state)
        +tick()
        +render(Graphics g)
    }
    
    class GameObject {
        <<abstract>>
        #x: float
        #y: float
        #velX: float
        #velY: float
        +tick()*
        +render(Graphics g)*
        +getBounds(): Rectangle
    }
    
    class Player {
        +tick()
        +render(Graphics g)
    }
    
    class Enemy {
        +tick()
        +render(Graphics g)
    }

    GameEngine --> StateManager
    StateManager "1" *-- "*" GameObject : manages
    GameObject <|-- Player
    GameObject <|-- Enemy
```


---

## ⚙️ Kurulum ve Derleme

### 1. Çerçeveyi Klonla
```bash
git clone https://github.com/Beraty14/ArcaneSpire.git
cd ArcaneSpire
```

### 2. Derleyin (Doğrudan veya Maven/Gradle ile)
```bash
javac -d bin src/com/arcanespire/main/*.java
```

### 3. Motoru Çalıştırın
```bash
java -cp bin com.arcanespire.main.Game
```

---

## 🎮 Kullanım Örneği
Oyununuzda özel bir varlık oluşturmak için:

```java
public class Wizard extends GameObject {
    public Wizard(float x, float y, ID id) {
        super(x, y, id);
    }

    @Override
    public void tick() {
        x += velX;
        y += velY;
    }

    @Override
    public void render(Graphics g) {
        g.setColor(Color.CYAN);
        g.fillRect((int)x, (int)y, 32, 32);
    }
}
```
