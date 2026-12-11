# MiniMax-H3 Track 1 on Ascend A3

The four-card TP2/SP2 input-exchange candidate reduced median 50-step generation from 249.986 to 245.686 seconds. The two videos below were generated independently with the same prompt and seed. All 124 RGB frames and 165,600 stereo PCM samples per channel match.

- [Full reproduction archive, raw results, scripts and source patches](h3-track1-a3.zip)
- [A1 · baseline video and audio](sp2-A1-baseline.mp4)
- [B1 · pre-QKV INT8 input exchange video and audio](sp2-B1-pre-qkv.mp4)

ZIP SHA-256 is `351ef2e0141d6fd5bb5fe026b8e1b260dd8800b19ccaec38b4159106f42fedbc`. After extraction, run `python3 repro/verify_campaign.py e2e` and `python3 repro/verify_micro.py micro` to check the records. For a frame- and sample-level comparison with PyAV, run `python3 repro/compare_media.py e2e/sp2-A1/measured-0.mp4 e2e/sp2-B1/measured-0.mp4`.
