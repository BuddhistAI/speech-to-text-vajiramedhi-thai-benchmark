---
pretty_name: Speech to text, V. Vajiramedhi (Thai)
license: mit
language:
- th
tags:
- buddhism
- benchmark
- speech
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: test
    path: data/v1/test.jsonl
---

# Speech to text, V. Vajiramedhi (Thai) benchmark

**Version:** 0.1.0 · **Maturity:** Example · **Task:** speech-to-text · **Scorer:** `scorer/score.py` 0.2.0

This benchmark measures how well a model writes down the Thai speech of one teacher, V. Vajiramedhi.
It is **not ready to use**: 150 candidate clips are cut, but nobody has listened to them and nothing is transcribed.

## Data

- `review/sources.jsonl`: 20 candidate videos (15.5 hours), 0 with human-made Thai subtitles.
- `review/clips.jsonl`: 150 candidate clips of 16 to 24 seconds (49 minutes) from 20 videos.
- `data/v1/test.jsonl`: one item per checked clip. Empty for now.
- `audio/`: the clips, 16 kHz mono FLAC. `python3 scripts/get_audio.py` can rebuild a missing clip from YouTube.

## Coverage target

About 150 kept clips of 16 to 24 seconds (50 minutes), from at least 12 videos.
Include formal teachings and questions and answers, older and newer recordings, and good and poor audio.

## How the clips are picked

By script, from the first 20 minutes of each video: cut at pauses, skipping the first minute, and kept only where Whisper detects Thai and the voice matches the one heard in the most videos of this set.
The script can be wrong. Check that every kept clip really is V. Vajiramedhi, speaking Thai.

## Sources

Found by searching YouTube on 23 December 2026 and filtering titles and channel names by script.
Nobody has watched them yet, so some may contain another speaker, chanting, a translation or another language.
The videos belong to their publishers and do not state an open license. See [License and credit](#license-and-credit) before you reuse the audio.

| Video | Channel | Title | Minutes | Subtitles |
|---|---|---|---|---|
| [WRFONMErMHY](https://www.youtube.com/watch?v=WRFONMErMHY) | ว.วชิรเมธี v.vajiramedhi | ตอบคำถามสำคัญของชีวิต โดย ท่าน ว.วชิรเมธี | 38 |  |
| [iPb1QdryYVU](https://www.youtube.com/watch?v=iPb1QdryYVU) | WoodyWorld | “ท่าน ว.วชิรเมธี” คนยุคนี้หันหลังให้ศาสนา พระต้องถามตัวเอง พลาดตรงไหน? / WOODY FM | 17 |  |
| [WwwXH_QN8U8](https://www.youtube.com/watch?v=WwwXH_QN8U8) | jewwwkung | ว.วชิรเมธี คำถามแห่งชีวิต part 1/4 | 11 |  |
| [Mot0a1HOHGE](https://www.youtube.com/watch?v=Mot0a1HOHGE) | บารมีธรรม นําพาความสุขใจ | เดี๋ยวมันก็จะผ่านไป ธรรมะดีๆ จาก... ท่าน ว วชิรเมธี! | 55 |  |
| [EAHcq5ki-8c](https://www.youtube.com/watch?v=EAHcq5ki-8c) | ฟังธรรมะ ว.วชิรเมธี | ๗ เคล็ดวิธีมีความสุข โดย ท่าน ว.วชิรเมธี ไร่เชิญตะวัน (พระมหาวุฒิชัย - พระเมธีวชิโรดม) | 50 |  |
| [rDtwhqO3eB0](https://www.youtube.com/watch?v=rDtwhqO3eB0) | Nipaporn Saensamart | ท่าน ว.วชิรเมธีกับวู้ดดี้ (เต็ม) | 123 |  |
| [CWRf7RyQCUY](https://www.youtube.com/watch?v=CWRf7RyQCUY) | ฟังธรรมะ ว.วชิรเมธี | ท่าน ว.วชิรเมธี ให้พรปีใหม่ 2567  ล่าสุด (พระมหาวุฒิชัย - พระเมธีวชิโรดม) ไร่เชิญตะวัน | 51 |  |
| [5ZMY3hcW6Cg](https://www.youtube.com/watch?v=5ZMY3hcW6Cg) | ฟังธรรมะ ว.วชิรเมธี | จะสุขหรือทุกข์ เดี๋ยวมันก็ผ่านไป โดย ท่าน ว.วชิรเมธี ไร่เชิญตะวัน (พระมหาวุฒิชัย - พระเมธี | 81 |  |
| [qT-oaKKOv5A](https://www.youtube.com/watch?v=qT-oaKKOv5A) | ฟังธรรมะ ว.วชิรเมธี | แค่เข้าใจ ยอมรับ ธรรมดาของชีวิต โดย ท่าน ว.วชิรเมธี (พระมหาวุฒิชัย  - พระเมธีวชิโรดม) ไร่เ | 56 |  |
| [3MEqd_cRyPI](https://www.youtube.com/watch?v=3MEqd_cRyPI) | Thanawut Tibamrung | 1 ชีวิต 3 สัจธรรม - ว.วชิรเมธี | 51 |  |
| [lOwTV1IZsvw](https://www.youtube.com/watch?v=lOwTV1IZsvw) | ฟังธรรมะ ว.วชิรเมธี | ๗ เคล็ดวิธีมีความสุข โดย ท่าน ว.วชิรเมธี ไร่เชิญตะวัน (พระมหาวุฒิชัย - พระเมธีวชิโรดม) | 50 |  |
| [l6RTv3mXExE](https://www.youtube.com/watch?v=l6RTv3mXExE) | สุริยะพงษ์ วิชัย | ธรรมะบรรยาย ท่าน ว  วชิรเมธี | 76 |  |
| [gEs5yCnWEDE](https://www.youtube.com/watch?v=gEs5yCnWEDE) | ว.วชิรเมธี v.vajiramedhi | เปิดโลกเปิดเล่ม กับ ท่าน ว.วชิรเมธี (หนูดี สัมภาษณ์) | 24 |  |
| [sP55Y3vRID0](https://www.youtube.com/watch?v=sP55Y3vRID0) | ว.วชิรเมธี v.vajiramedhi | ว.วชิรเมธี - ทำตัวง่าย ๆ ทำใจร่ม ๆ มองโลกกลม ๆ ว่ามีแต่ธรรมะ | 68 |  |
| [MTsG-f6vR9s](https://www.youtube.com/watch?v=MTsG-f6vR9s) | yoshimarutube | WooDy Talk - การเมืองไทย - ท่าน ว.วชิรเมธี [1/4] | 9 |  |
| [4_1-fWt_moU](https://www.youtube.com/watch?v=4_1-fWt_moU) | ฟังธรรมะ ว.วชิรเมธี | วางใจเป็น..ก็เห็นสุข โดย ท่าน ว.วชิรเมธี  (พระมหาวุฒิชัย - พระเมธีวชิโรดม) ไร่เชิญตะวัน | 58 |  |
| [i-ePZ0wTYlQ](https://www.youtube.com/watch?v=i-ePZ0wTYlQ) | GMlive Online | GMLive - สัมภาษณ์ท่านว.วชิรเมธี ตอนที่ 1 | 9 |  |
| [wBGMQkAsuFU](https://www.youtube.com/watch?v=wBGMQkAsuFU) | yoshimarutube | Woody เกิดมาคุย - ว.วชิรเมธี 1/4 | 10 |  |
| [jYv0-_XWvs8](https://www.youtube.com/watch?v=jYv0-_XWvs8) | OVERDRIVE LIVE | OVERDRIVE LiVE ICONIC SERIES EP8 - A Life You Can Define With V. Vajiramedhi | 71 |  |
| [BDN9cw8J6e8](https://www.youtube.com/watch?v=BDN9cw8J6e8) | GMlive Online | GMLive - สัมภาษณ์ท่านว.วชิรเมธี ตอนที่ 2 | 10 |  |

## Transcribe and check

1. Download this repo with its `audio/` folder.
2. In `review/transcripts.tsv`, listen to each clip. Put `y` in `keep` if only the teacher speaks Thai in it. Fill in `setting`, `topic`, `audio_quality` and `transcript`.
3. Write what is said. Keep repeated words. Do not correct the grammar. A `draft`, taken from the video's subtitles where it has any, is only a starting point.
4. Run `python3 scripts/build_test.py`, then `python3 scripts/check.py`.

## Compare systems

```bash
python3 scorer/score.py --data data/v1/test.jsonl --predictions predictions.jsonl > scores.json
python3 scorer/compare.py systems/*.jsonl
```

`predictions.jsonl` has one line per item: `{"id": ..., "output": ...}`. Lower error rates are better. The main score is `cer`.

## License and credit

MIT for the code and lists in this repo. **The MIT license does not cover the audio.** The clips in `audio/` are short excerpts from public videos, shared here to test speech-to-text systems. The rights stay with their owners. If you own the rights to a clip and want it removed, open an issue in this repo. Transcribers and reviewers: none yet.
