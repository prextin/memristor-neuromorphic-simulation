# Memristor-Based Neuromorphic Computing: Simulation Studies

HP Labs memristör modelinin Python ile simülasyonu: sabit akım altında direnç değişimi, pinched hysteresis loop, darbeli akımla sinaptik plastisite ve memristör sinapslarla basit nöron karar mantığı. Çanakkale Onsekiz Mart Üniversitesi Fizik lisans bitirme tezi kapsamındaki çalışmalardır.

## Notebook'lar

| Notebook | İçerik |
|---|---|
| `01_constant_current_memory.ipynb` | Sabit akım altında direncin zamanla değişimi ve akım kesilince durumun korunması (hafıza etkisi) |
| `02_pinched_hysteresis.ipynb` | 2, 10 ve 50 Hz sinüs akımda I-V karakteristiği ve pinched hysteresis loop |
| `03_spike_synaptic_plasticity.ipynb` | Darbeli akımla sinaptik ağırlık (direnç) değişimi ve sınır koşulları |
| `04_synapse_or_gate.ipynb` | İki sinaps akımının toplanıp eşikle karşılaştırılması, OR kapısı davranışı |

## Model

HP Labs (2008) memristör modeli kullanılmıştır:

- Direnç: R(w) = Ron·(w/D) + Roff·(1 − w/D)
- Durum değişkeni: dw/dt = µv·(Ron/D)·I(t)
- Parametreler: Ron = 100 Ω, Roff = 16 kΩ, D = 10 nm, µv = 1e-14 m²/Vs
- Sınır koşulu: w değeri 0 ile D arasında tutulur (basit kırpma)

## Nasıl çalıştırılır

```
pip install numpy scipy matplotlib jupyter
jupyter notebook
```

Notebook'ları açıp **Run All** ile çalıştırabilirsin.

## Sınırlamalar

- Sınır koşulu kırpma (clipping) ile uygulanmıştır, pencere fonksiyonu (örneğin Joglekar) kullanılmamıştır.
- 4. notebook'ta sinaps dirençleri sabit alınmıştır, öğrenme dinamiği modellenmemiştir.

## Araçlar

Python, NumPy, SciPy, Matplotlib, Jupyter
