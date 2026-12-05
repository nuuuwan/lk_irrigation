# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_06:11:27-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,968 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 06:11:27 | Horowpothana (Yan Oya) | 3.33 | 🟢 Normal | -0.048 |  |
| 2026-12-05 06:09:04 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.017 |  |
| 2026-12-05 06:08:48 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 06:08:21 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:07:41 | Peradeniya (Mahaweli Ganga) | 2.32 | 🟢 Normal | -0.054 |  |
| 2026-12-05 06:07:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.02 | 🟡 Alert | -0.038 |  |
| 2026-12-05 06:07:21 | Hanwella (Kelani Ganga) | 1.97 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:07:14 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-05 06:06:28 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -108.000 |  |
| 2026-12-05 06:06:27 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -108.000 |  |
| 2026-12-05 06:06:18 | Weraganthota (Mahaweli Ganga) | -0.92 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-05 06:06:10 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.168 |  |
| 2026-12-05 06:05:45 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:05:05 | Manampitiya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.010 |  |
| 2026-12-05 06:04:54 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | -0.038 |  |
| 2026-12-05 06:04:32 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | -0.050 |  |
| 2026-12-05 06:04:15 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.003 |  |
| 2026-12-05 06:04:05 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.029 |  |
| 2026-12-05 06:03:28 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 06:03:23 | Magura (Kalu Ganga) | 3.92 | 🟢 Normal | -0.135 |  |
| 2026-12-05 06:03:09 | Panadugama (Nilwala Ganga) | 5.05 | 🟡 Alert | -3.600 |  |
| 2026-12-05 06:03:07 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:02:57 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | -0.045 |  |
| 2026-12-05 06:02:49 | Glencourse (Kelani Ganga) | 9.98 | 🟢 Normal | -0.071 |  |
| 2026-12-05 06:02:37 | Thawalama (Gin Ganga) | 2.91 | 🟢 Normal | -0.030 |  |
| 2026-12-05 06:02:29 | Panadugama (Nilwala Ganga) | 5.09 | 🟡 Alert | -3.600 |  |
| 2026-12-05 06:02:27 | Giriulla (Maha Oya) | 1.55 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 06:02:15 | Dunamale (Aththanagalu Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:02:12 | Badalgama (Maha Oya) | 2.77 | 🟢 Normal | -0.010 |  |
| 2026-12-05 06:02:04 | Siyambalanduwa (Heda Oya) | 1.18 | 🟢 Normal | -0.039 |  |
| 2026-12-05 06:01:57 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:01:30 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.037 |  |
| 2026-12-05 06:01:28 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.021 |  |
| 2026-12-05 06:01:18 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.032 |  |
| 2026-12-05 06:01:14 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:01:13 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.011 |  |
| 2026-12-05 05:48:24 | Dunamale (Aththanagalu Oya) | 2.13 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 06:07:14 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-05 06:07:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.02 | 🟡 Alert | -0.038 |  |
| 2026-12-05 06:03:09 | Panadugama (Nilwala Ganga) | 5.05 | 🟡 Alert | -3.600 |  |
| 2026-12-05 06:06:18 | Weraganthota (Mahaweli Ganga) | -0.92 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-05 06:08:48 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 06:02:27 | Giriulla (Maha Oya) | 1.55 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 05:03:34 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 06:03:28 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 06:01:14 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:03:07 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:01:57 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:05:45 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:08:21 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:07:21 | Hanwella (Kelani Ganga) | 1.97 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:11:03 | Baddegama (Gin Ganga) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:02:15 | Dunamale (Aththanagalu Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 06:04:15 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.003 |  |
| 2026-12-05 04:30:46 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.007 |  |
| 2026-12-05 06:02:12 | Badalgama (Maha Oya) | 2.77 | 🟢 Normal | -0.010 |  |
| 2026-12-05 06:05:05 | Manampitiya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.010 |  |
| 2026-12-05 06:01:13 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.011 |  |
| 2026-12-05 06:09:04 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | -0.017 |  |
| 2026-12-05 06:01:28 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.021 |  |
| 2026-12-05 06:04:05 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.029 |  |
| 2026-12-05 06:02:37 | Thawalama (Gin Ganga) | 2.91 | 🟢 Normal | -0.030 |  |
| 2026-12-05 06:01:18 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.032 |  |
| 2026-12-05 06:01:30 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.037 |  |
| 2026-12-05 06:04:54 | Ellagawa (Kalu Ganga) | 5.65 | 🟢 Normal | -0.038 |  |
| 2026-12-05 06:02:04 | Siyambalanduwa (Heda Oya) | 1.18 | 🟢 Normal | -0.039 |  |
| 2026-12-05 06:02:57 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | -0.045 |  |
| 2026-12-05 06:11:27 | Horowpothana (Yan Oya) | 3.33 | 🟢 Normal | -0.048 |  |
| 2026-12-05 06:04:32 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | -0.050 |  |
| 2026-12-05 06:07:41 | Peradeniya (Mahaweli Ganga) | 2.32 | 🟢 Normal | -0.054 |  |
| 2026-12-05 06:02:49 | Glencourse (Kelani Ganga) | 9.98 | 🟢 Normal | -0.071 |  |
| 2026-12-05 06:03:23 | Magura (Kalu Ganga) | 3.92 | 🟢 Normal | -0.135 |  |
| 2026-12-05 06:06:10 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.168 |  |
| 2026-12-05 06:06:28 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -108.000 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)