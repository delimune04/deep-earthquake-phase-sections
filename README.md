# Deep-Earthquake Phase Section Plots (KIGAM KG network)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24620211.svg)](https://doi.org/10.5281/zenodo.24620211)

[한국어 설명은 아래](#한국어)

Python scripts that download broadband waveforms of a deep-focus earthquake, predict body-wave and core-reflected phase arrivals with TauP (iasp91), and draw a record section aligned on the P arrival. The main case is the 2024-10-30 M5.9–6.0 deep event (source depth 509 km), recorded by the KIGAM `KG` network in Korea. The second script repeats the workflow for the 2013-05-24 Sea of Okhotsk deep earthquake (M8.3, 598 km).

Written during undergraduate research in the Seismology Lab, Department of Earth and Environmental Sciences, Korea University (January–April 2025).

## What the scripts do

1. Look up the event in the IRIS (NEIC PDE) catalogue and take the first match.
2. Compute the epicentral distance to every station in `src/kquake_stations.csv`, then the travel times of P, PcP, S, ScS, PcS and ScP.
3. Download `BH?` waveforms (cached as ObsPy pickles), remove the instrument response, filter them (0.02–0.2 Hz), normalise them and rotate ZNE → LQT.
4. Shift every trace so that P = 0 s and plot it against distance, with marks at the predicted phase times.

| Script | Event | Waveform source | Plotted component |
| --- | --- | --- | --- |
| `src/korea_seismic_drawer.py` | 2024-10-30, M5.9–6.0, 509 km | KIGAM FDSN (`quake.kigam.re.kr`), token required | T |
| `src/okhotsk_seismic_drawer.py` | 2013-05-24, M8+, 598.1 km | IRIS FDSN | all |

## Setup

```bash
python -m pip install -r requirements.txt
```

The KIGAM web service needs a personal API token. The token is not stored in this repository; set it as an environment variable before running the Korea script:

```bash
export KIGAM_API_TOKEN="your-token"          # macOS / Linux
# PowerShell: $env:KIGAM_API_TOKEN = "your-token"
python src/korea_seismic_drawer.py
python src/okhotsk_seismic_drawer.py         # IRIS only, no token
```

The event window, magnitude range and source depth are set at the top of each script.

## Outputs

Everything is written to `output/` (or to the directory in `GEOPHYSICS_OUTPUT_DIR`), which git ignores:

- `korea_event_arrivals.csv` or `okhotsk_event_arrivals.csv`: distance and predicted arrival time of each phase per station
- `KIGAM_KG61_metadata.xml`: station metadata with responses (Korea script)
- `waveform_cache/`: downloaded waveforms, so that later runs skip the download

Waveforms and metadata are not redistributed here. Download them yourself from KIGAM and IRIS under their terms of use.

## Known limitations

- The first catalogue match is used as the event; check the printed list if the window contains several events.
- The source depth is entered by hand rather than read from the catalogue.
- In the Korea script, the block that builds `sensitivity_removed_stream` and `response_removed_stream` works on traces whose response was already removed, and its result is not used in the plot. It is left as it was in the original analysis.
- A full run needs network access to KIGAM and IRIS.

## Citation

Cite with [`CITATION.cff`](CITATION.cff) or the Zenodo DOI [10.5281/zenodo.24620211](https://doi.org/10.5281/zenodo.24620211) (all versions).

## License

The code is released under the [MIT License](LICENSE). Waveform data and station metadata are not part of this repository and remain under the terms of KIGAM and IRIS.

## Data sources

- Waveforms and station metadata: Korea Institute of Geoscience and Mineral Resources (KIGAM) seismic data service, `KG` network
- Event catalogue and Okhotsk waveforms: IRIS Data Management Center (NEIC PDE catalogue)
- Travel times: ObsPy TauP with the iasp91 model

---

## 한국어

심발지진(심원지진)의 광대역 파형을 내려받아, TauP(iasp91)로 실체파와 핵 반사파(PcP, ScS, PcS, ScP)의 도착 시각을 예측하고, P파 도착을 0초로 맞춘 기록 단면도(record section)를 그리는 스크립트입니다. 고려대학교 지구환경과학과 지진학연구실 학부연구(2025년 1~4월) 중에 작성했습니다.

- `src/korea_seismic_drawer.py`: 2024-10-30 규모 5.9~6.0, 깊이 509 km 지진을 한국지질자원연구원(KIGAM) KG 관측망으로 분석합니다. KIGAM API 토큰이 필요합니다.
- `src/okhotsk_seismic_drawer.py`: 2013-05-24 오호츠크해 심발지진(깊이 598.1 km)을 IRIS 자료로 분석합니다.

실행 전에 `pip install -r requirements.txt`로 패키지를 설치하고, KIGAM에서 발급받은 토큰을 환경변수 `KIGAM_API_TOKEN`에 넣습니다. 토큰은 저장소에 올리지 않습니다(`.env.example` 참고). 결과는 `output/` 폴더에 저장되며 git에 올라가지 않습니다. 파형과 관측소 메타데이터는 이 저장소에서 재배포하지 않으니 KIGAM·IRIS에서 직접 내려받으세요.
