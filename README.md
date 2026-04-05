---
language:
- hu
license: mit
tags:
- whisper
- ctranslate2
- faster-whisper
- hungarian
- speech-recognition
- automatic-speech-recognition
- lora
pipeline_tag: automatic-speech-recognition
base_model: openai/whisper-large-v3-turbo
---

# Whisper Large v3 Turbo — Hungarian LoRA (CTranslate2)

Kifejezetten magyar nyelvre **LoRA fine-tune-olt** Whisper `large-v3-turbo` modell, amely a hivatalos gyári modell magyar felismérési pontatlanságait és hallucinációit javítja (pl. speciális magyar karakterek, nevek, ragozás).

Ez a repó a **CTranslate2 gyorsított (quantized)** verziót tartalmazza, amely tökéletesen használható a népszerű `faster-whisper` Python könyvtárral valós idejű (streaming) vagy batch átíráshoz, extra alacsony VRAM igény mellett.

---

## Highlights

- **Magyarra optimalizálva:** Kijavítja az OpenAI alapmodell hallucinációit (pl. amikor csöndben kitalál szavakat).
- **Extrém gyors inference:** CTranslate2 motorral számolva, 8-bit kvantálással percek hanganyagát másodpercek alatt írja át.
- **Low VRAM:** Kisebb fogyasztás, akár 4GB-8GB VRAM-os gépeken is kényelmesen fut az F5-TTS modell mellett.
- **Tökéletes párosítás F5-TTS-el:** Kifejezetten ajánlott F5-TTS automatikus referenciaszöveg (ref_text) generálásához, mivel az F5-TTS rendkívül érzékeny a pontatlan leíratokra.

## Quick Start (Python)

A modell használatához a `faster-whisper` csomag szükséges:
```bash
pip install faster-whisper
```

**Használat:**
```python
from faster_whisper import WhisperModel

# A modell letöltése automatikusan a Hugging Facéről
model_id = "Maxdorger29/whisper-large-v3-turbo-hungarian-lora"

# Float16 számítás engedélyezése GPU-n
model = WhisperModel(model_id, device="cuda", compute_type="float16")

segments, info = model.transcribe("magyar_hang_minta.wav", language="hu")

print(f"Beszéd nyelve: {info.language} ({info.language_probability:.2f})")
for segment in segments:
    print(f"[{segment.start:.2f}s -> {segment.end:.2f}s] {segment.text}")
```

## Repository Áttekintő

| File | Size | Description |
|---|---|---|
| `model.bin` | ~1.6 GB | CTranslate2-re alakított és integrált FP16 model súlyok |
| `config.json` | <1 KB | CTranslate2 konfiguráció |
| `vocabulary.json` | ~3 MB | Tokenek és szótár |

## Links

- **Hugging Face (Model Weights):** [huggingface.co/Maxdorger29/whisper-large-v3-turbo-hungarian-lora](https://huggingface.co/Maxdorger29/whisper-large-v3-turbo-hungarian-lora)
- **GitHub (Issues & Discussion):** [github.com/Maxdorger/whisper-hungarian-lora](https://github.com/Maxdorger/whisper-hungarian-lora)

## Companion Model (F5-TTS)

Ezt a modellt eredetileg a [**Maxdorger29/f5-tts-hungarian**](https://huggingface.co/Maxdorger29/f5-tts-hungarian) projekt háttérmotorjának fejlesztettük, a referenciaszövegek (ref_text) milliméterpontos leírásához. A legmagasabb minőségű hangklónozáshoz az F5-TTS esetében ez a modell biztosítja a transzkripciót.

## Support the Project

A nyílt forráskódú LLM/TTS/STT modellek építése kifejezetten GPU-igényes feladat. Ha a magyosított Whisper LoRA felgyorsította a mindennapi munkádat vagy projektjeidet, egy kávéval közvetlenül a következő epochok futtatását támogatod! ☕ 

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20this%20project-ff5f5f?logo=ko-fi&logoColor=white)](https://ko-fi.com/maxdorger29)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Support-yellow?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/maxdorger29)

## License

Ez a modell és a finomhangolás nyíltan használható (MIT licensz az optimalizáló scriptekhez és közzétett súlyokhoz, feltéve hogy a használat nem sérti az eredeti *OpenAI Whisper large-v3-turbo* felhasználási feltételeit).

Kérdés, PR, vagy jobb dataset? Keress minket bátran GitHub-on!

---
*Magyar közösség számára finomhangolva / Fine-tuned for the Hungarian Open-Source AI Community.*
