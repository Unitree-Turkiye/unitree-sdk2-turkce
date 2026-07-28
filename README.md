<div align="center">

# 🇹🇷 Unitree SDK2 Türkçe Rehber

**Unitree Robotics Türkiye Resmi Distribütörü · [Robotlar.org](https://www.robotlar.org)**

👉 **Tam Türkçe kurulum & örnek kod: [robotlar.org/unitree/sdk-rehberi](https://www.robotlar.org/unitree/sdk-rehberi)**

</div>

---

## 🤖 Bu Proje Nedir?

Unitree **SDK2** (`unitree_sdk2` / `unitree_sdk2_python`), Unitree robotlarını **DDS** üzerinden düşük seviye (low-level, eklem/motor) ve yüksek seviye (high-level, hareket komutları) kontrol etmek için kullanılan resmi geliştirici kütüphanesidir. Desteklenen robotlar: **Go2, Go2-W, B2, G1, H1, H2, R1, A2**.

Bu depo, Unitree'nin Türkiye resmi distribütörü **Robotlar.org** tarafından hazırlanan Türkçe kurulum, DDS ağ yapılandırması ve örnek kod içeriğidir.

## 📋 Ön Gereksinimler

- Python ≥ 3.8 (Python arayüzü için)
- Robotla aynı ağda bir bilgisayar (Ethernet önerilir)
- Robotun IP'si ile aynı subnet (ör. `192.168.123.x`)

## ⚙️ Kurulum (Python)

```bash
# Bağımlılıklar
pip3 install cyclonedds==0.10.2 numpy opencv-python

# Kaynaktan kurulum
git clone https://github.com/unitreerobotics/unitree_sdk2_python.git
cd unitree_sdk2_python
pip3 install -e .
```

> ℹ️ `cyclonedds` sürümü **0.10.2** olmalı; farklı sürüm DDS uyumsuzluğu çıkarır.

## 🚀 Hızlı Başlangıç — Go2 hareket komutu

```python
from unitree_sdk2py.core.channel import ChannelFactoryInitialize
from unitree_sdk2py.go2.sport.sport_client import SportClient

# 0 = domain id, "eth0" = robota bağlı ağ arayüzün
ChannelFactoryInitialize(0, "eth0")

sport = SportClient()
sport.Init()
sport.SetTimeout(10.0)

sport.StandUp()      # ayağa kalk
sport.Move(0.3, 0, 0)  # 0.3 m/s ileri
```

## 🧩 Düşük Seviye (low-level) durum okuma

```python
from unitree_sdk2py.core.channel import ChannelSubscriber, ChannelFactoryInitialize
from unitree_sdk2py.idl.default import unitree_go_msg_dds__LowState_

ChannelFactoryInitialize(0, "eth0")
sub = ChannelSubscriber("rt/lowstate", unitree_go_msg_dds__LowState_)
sub.Init()
state = sub.Read()
print("IMU:", state.imu_state.rpy)          # roll-pitch-yaw
print("Motor 0 açı:", state.motor_state[0].q)
```

## 🛠 Sık Karşılaşılan Sorunlar

- **Robottan veri gelmiyor:** ağ arayüzü adını (`eth0`, `enp2s0`...) doğru ver; `ip addr` ile kontrol et.
- **DDS bağlanmıyor:** `cyclonedds==0.10.2` sürümünü teyit et; robot ve PC aynı subnet'te mi bak.
- **Yüksek seviye komut çalışmıyor:** robotun spor/servis modunun açık olduğundan emin ol.

## 📚 Türkçe Rehberler

- **[Unitree SDK Kurulum & Kullanım Rehberi →](https://www.robotlar.org/unitree/sdk-rehberi)**
- [Go2 SDK Geliştirme Rehberi →](https://www.robotlar.org/unitree/go2-sdk-gelistirme-rehberi)
- [Go2 / G1 WebRTC Bağlantısı →](https://www.robotlar.org/unitree/go2-g1-webrtc-baglantisi)
- [Tüm Unitree Açık Kaynak Rehberleri →](https://www.robotlar.org/unitree/acik-kaynak)

## 🤖 Unitree Robot Modelleri

- [Unitree Go2](https://www.robotlar.org/tr/kopek-robotlar/unitree-go2) · [Unitree B2](https://www.robotlar.org/tr/kopek-robotlar/unitree-b2)
- [Unitree G1](https://www.robotlar.org/tr/insansi-robotlar/unitree-g1) · [Unitree H2](https://www.robotlar.org/tr/insansi-robotlar/unitree-h2)
- [Tüm Unitree Robotları →](https://www.robotlar.org/tr/unitree-robotics)

## 🔗 İlgili Unitree Türkçe Depoları

[SDK2](https://github.com/Unitree-Turkiye/unitree-sdk2-turkce) ·
[Teleoperasyon](https://github.com/Unitree-Turkiye/unitree-teleoperasyon-turkce) ·
[RL Gym](https://github.com/Unitree-Turkiye/unitree-rl-gym-turkce) ·
[MuJoCo](https://github.com/Unitree-Turkiye/unitree-mujoco-turkce) ·
[ROS2](https://github.com/Unitree-Turkiye/unitree-ros2-turkce) ·
[VLA](https://github.com/Unitree-Turkiye/unitree-vla-turkce) ·
[🏠 Unitree Türkiye](https://github.com/Unitree-Turkiye)

---

> ℹ️ **Unitree Türkiye** — Unitree Robotics'in Türkiye resmi satış & teknik distribütörü. Robot tedariki, kurulum, eğitim ve Türkçe SDK desteği: **[robotlar.org](https://www.robotlar.org/tr/unitree-turkiye-partneri)** · 📧 info@robotlar.org

© 2026 **www.robotlar.org** — *Türkiye'de robotik iş gücü Robotlar.org'dan başlar.*
