---
title: 'DramaScribe: A Multimodal Pipeline for Speaker Attribution and Transcript Generation from Subtitle-Bearing Asian Drama Video Without Target-Language Knowledge'

tags:
  - Python
  - speech recognition
  - speaker diarization
  - OCR
  - subtitles
  - multilingual
  - Korean
  - Japanese
  - Mandarin
  - Hindi
  - Russian

authors:
  - name: Natalya Kondrashova
    orcid: 0000-0000-0000-1111
    affiliation: 1
  - name: Francis Ruambo
    orcid: 0000-0000-0000-0000
    affiliation: 2
  - name: Elijah Masanga
    affiliation: 3

affiliations:
  - name: ITMO University, Russia
    index: 1
  - name: Wuhan University, China
    index: 2
  - name: Damotiva, Tanzania
    index: 3

date: 21 February 2026
bibliography: paper.bib
---

# Summary

**DramaScribe** is an open-source Python pipeline that turns any subtitle-bearing drama video into a speaker-attributed, English-readable transcript—without the viewer needing any knowledge of the source language. Given a video file with burned-in English subtitles, DramaScribe: (1) extracts subtitle text and timestamps from video frames using optical character recognition (OCR); (2) aligns subtitle segments with audio using temporal matching; (3) runs automatic speech recognition (ASR) on the source-language audio to obtain fine-grained word timestamps; (4) assigns speaker identities to each subtitle line via diarization constrained by subtitle change-point boundaries; and (5) emits a structured `(speaker_id, start_time, end_time, english_text)` transcript that any viewer can read.

DramaScribe targets six source-language groups common in globally distributed drama content: Korean, Japanese, Taiwanese Mandarin, Mainland Chinese Mandarin, Hindi, and Russian. It is designed as a modular, command-line tool with interchangeable backends for each processing stage, enabling researchers to swap OCR engines, ASR models, translation models, and diarization systems without changing the pipeline logic.

The software is released under the MIT License and hosted on GitHub. It can be installed via `pip install dramascribe` and invoked as `dramascribe process --video drama.mp4 --lang ko --output transcript.json`. All processing stages rely on freely available, open-source dependencies: [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) for subtitle extraction, [OpenAI Whisper](https://github.com/openai/whisper) for ASR, [Helsinki-NLP opus-mt](https://huggingface.co/Helsinki-NLP) models for optional back-translation, and [pyannote.audio](https://github.com/pyannote/pyannote-audio) for speaker diarization.

# Statement of Need

Researchers in linguistics, media studies, cultural analytics, and natural language processing increasingly work with non-English video corpora — yet speaker-labeled transcripts of Asian drama content are almost entirely unavailable. Manually transcribing and labeling speaker turns across hundreds of hours of Korean, Japanese, or Hindi drama is prohibitively expensive, and existing tools address only fragments of the pipeline: ASR tools produce source-language text with no speaker labels; subtitle files lack speaker attribution; diarization tools produce speaker segments with no readable text.

A common workaround is to run ASR on the audio and then machine-translate the output to English. However, this ASR-then-translate approach compounds errors in a language-dependent way: tone-confused homophones in Mandarin, morphological confusions in Korean, and retroflex acoustic confusability in Hindi each produce plausible but wrong source-language tokens that cascade into translation errors. Our companion research paper [@kondrashova2026] demonstrates that this compounding reduces output BLEU by more than 30 points on average relative to using the embedded English subtitle directly as the text signal.

DramaScribe addresses this gap by treating the embedded English subtitle as the primary text channel — a human-translated, near-verbatim rendering of the dialogue — and using ASR and diarization solely for speaker attribution and timing refinement. This design choice makes the pipeline robust to ASR language-model failures and allows non-Korean/Japanese/Mandarin-speaking researchers to work directly with drama corpora at scale.

Related software includes general-purpose diarization libraries such as pyannote.audio [@Bredin2020] and speaker-aware transcription tools built on Whisper such as whisperX [@bain2023whisperx]. Neither integrates subtitle OCR or uses subtitle timing as a diarization constraint. Video OCR tools such as PaddleOCR [@paddleocr2020] provide text detection but no speaker attribution or ASR alignment. DramaScribe is, to our knowledge, the first open-source tool to combine these components into a unified, language-agnostic pipeline targeting Asian drama content.

## Research Applications

DramaScribe enables several research directions that were previously impractical without manual annotation:

- **Cross-cultural dialogue analysis**: large-scale comparison of turn-taking patterns, interruption rates, and honorific register use across Korean, Japanese, and Mandarin drama genres.
- **Character network extraction**: automated construction of character interaction graphs from speaker-attributed dialogue across full drama seasons.
- **Multilingual NLP benchmarking**: generation of aligned (audio, source-language ASR, English subtitle) corpora for evaluating cross-lingual speech and text models.
- **Media accessibility research**: evaluation of how well automated speaker attribution supports deaf and hard-of-hearing viewers consuming subtitled foreign content.

The tool has been used to process 24 drama episodes (approximately 720 minutes) across six languages in the experiments described in [@kondrashova2026].

# Acknowledgements

The authors thank the developers of PaddleOCR, pyannote.audio, OpenAI Whisper, and the Helsinki-NLP team for making their models freely available. Development was supported by institutional resources at ITMO University, Wuhan University, and Damotiva.

# References