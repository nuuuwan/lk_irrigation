# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_19:02:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,170 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Moragaswewa — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Padiyathalawa — Alert; 🟡 Galgamuwa — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **12** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 19:02:53 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 19:02:42 | Giriulla (Maha Oya) | 3.08 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-08 19:02:34 | Thanamalwila (Kirindi Oya) | 1.92 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 19:02:32 | Yaka Wewa (Ma Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-08 19:02:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | -0.020 |  |
| 2026-12-08 19:02:01 | Nawalapitiya (Mahaweli Ganga) | 1.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-08 19:01:46 | Nakkala (Kumbukkan Oya) | 4.25 | 🟢 Normal | 0.675 | 🔺 Rising |
| 2026-12-08 19:01:29 | Kuda Oya (Kirindi Oya) | 2.05 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-08 19:01:20 | Holombuwa (Kelani Ganga) | 2.10 | 🟢 Normal | 0.431 | 🔺 Rising |
| 2026-12-08 19:00:10 | Wellawaya (Kirindi Oya) | 2.00 | 🟢 Normal | 0.321 | 🔺 Rising |
| 2026-12-08 18:59:44 | Magura (Kalu Ganga) | 1.76 | 🟢 Normal | -0.010 |  |
| 2026-12-08 18:29:43 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.007 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 18:02:46 | Moragaswewa (Deduru Oya) | 6.38 | 🟠 Minor Flood | 0.127 | 🔺 Rising |
| 2026-12-08 18:05:44 | Manampitiya (Mahaweli Ganga) | 5.35 | 🟠 Minor Flood | 0.031 | 🔺 Rising |
| 2026-12-08 18:29:43 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.007 | 🔺 Rising |
| 2026-12-08 18:02:33 | Padiyathalawa (Maduru Oya) | 4.10 | 🟡 Alert | 720.000 | 🔺 Rising |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-08 18:01:41 | Peradeniya (Mahaweli Ganga) | 5.40 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-08 18:00:28 | Horowpothana (Yan Oya) | 7.13 | 🟡 Alert | 0.012 | 🔺 Rising |
| 2026-12-08 18:06:23 | Panadugama (Nilwala Ganga) | 5.05 | 🟡 Alert | -0.019 |  |
| 2026-12-08 18:02:21 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 27.000 | 🔺 Rising |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-08 19:01:46 | Nakkala (Kumbukkan Oya) | 4.25 | 🟢 Normal | 0.675 | 🔺 Rising |
| 2026-12-08 19:01:20 | Holombuwa (Kelani Ganga) | 2.10 | 🟢 Normal | 0.431 | 🔺 Rising |
| 2026-12-08 18:05:01 | Thaldena (Mahaweli Ganga) | 2.56 | 🟢 Normal | 0.399 | 🔺 Rising |
| 2026-12-08 19:00:10 | Wellawaya (Kirindi Oya) | 2.00 | 🟢 Normal | 0.321 | 🔺 Rising |
| 2026-12-08 18:04:41 | Thawalama (Gin Ganga) | 2.12 | 🟢 Normal | 0.139 | 🔺 Rising |
| 2026-12-08 18:05:51 | Katharagama (Menik Ganga) | 1.88 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-08 18:03:06 | Siyambalanduwa (Heda Oya) | 2.99 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-08 19:02:42 | Giriulla (Maha Oya) | 3.08 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-08 19:01:29 | Kuda Oya (Kirindi Oya) | 2.05 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-08 18:06:23 | Deraniyagala (Kelani Ganga) | 0.82 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-08 19:02:01 | Nawalapitiya (Mahaweli Ganga) | 1.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-08 18:03:17 | Dunamale (Aththanagalu Oya) | 2.08 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-08 19:02:34 | Thanamalwila (Kirindi Oya) | 1.92 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 18:05:16 | Norwood (Kelani Ganga) | 1.14 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 18:12:02 | Badalgama (Maha Oya) | 3.82 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-08 18:04:49 | Rathnapura (Kalu Ganga) | 1.86 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-08 18:05:20 | Glencourse (Kelani Ganga) | 10.47 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-08 19:02:53 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 19:02:32 | Yaka Wewa (Ma Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-08 18:02:27 | Pitabeddara (Nilwala Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 18:00:32 | Moraketiya (Walawe Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-08 18:09:57 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-08 18:59:44 | Magura (Kalu Ganga) | 1.76 | 🟢 Normal | -0.010 |  |
| 2026-12-08 19:02:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | -0.020 |  |
| 2026-12-08 18:00:17 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.023 |  |
| 2026-12-08 18:00:24 | Baddegama (Gin Ganga) | 1.88 | 🟢 Normal | -0.023 |  |
| 2026-12-08 18:07:00 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | -0.039 |  |
| 2026-12-08 18:10:40 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.068 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)