# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_14:12:36-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,397 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert; 🟡 Kalawellawa (Millakanda) — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **0** measurements in the last **1 hour**.*

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 14:05:05 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 13:10:09 | Magura (Kalu Ganga) | 4.94 | 🟡 Alert | -0.029 |  |
| 2026-12-04 14:02:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.17 | 🟡 Alert | -0.030 |  |
| 2026-12-04 14:01:59 | Moragaswewa (Deduru Oya) | 2.02 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-04 14:07:13 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-04 14:04:44 | Peradeniya (Mahaweli Ganga) | 2.34 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-04 14:02:54 | Thawalama (Gin Ganga) | 2.24 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-04 14:04:14 | Thaldena (Mahaweli Ganga) | 0.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-04 14:07:57 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:02:21 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:04:48 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:02:01 | Glencourse (Kelani Ganga) | 10.31 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:05:58 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:12:36 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:06:02 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:01:18 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:01:22 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:00:55 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-04 14:00:39 | Pitabeddara (Nilwala Ganga) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-04 14:02:35 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-04 14:01:55 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-04 14:02:25 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.011 |  |
| 2026-12-04 14:06:26 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.011 |  |
| 2026-12-04 13:06:14 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | -0.012 |  |
| 2026-12-04 14:06:21 | Badalgama (Maha Oya) | 3.08 | 🟢 Normal | -0.019 |  |
| 2026-12-04 14:02:49 | Nakkala (Kumbukkan Oya) | 1.32 | 🟢 Normal | -0.020 |  |
| 2026-12-04 14:06:40 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | -0.027 |  |
| 2026-12-04 14:05:03 | Baddegama (Gin Ganga) | 3.03 | 🟢 Normal | -0.030 |  |
| 2026-12-04 14:02:08 | Putupaula (Kalu Ganga) | 1.35 | 🟢 Normal | -0.031 |  |
| 2026-12-04 14:02:06 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | -0.031 |  |
| 2026-12-04 14:03:49 | Ellagawa (Kalu Ganga) | 5.58 | 🟢 Normal | -0.039 |  |
| 2026-12-04 14:01:23 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.039 |  |
| 2026-12-04 14:02:08 | Yaka Wewa (Ma Oya) | 0.93 | 🟢 Normal | -0.040 |  |
| 2026-12-04 14:06:51 | Rathnapura (Kalu Ganga) | 1.75 | 🟢 Normal | -0.040 |  |
| 2026-12-04 14:00:25 | Weraganthota (Mahaweli Ganga) | -2.15 | 🟢 Normal | -0.042 |  |
| 2026-12-04 14:03:38 | Hanwella (Kelani Ganga) | 2.41 | 🟢 Normal | -0.050 |  |
| 2026-12-04 14:07:16 | Manampitiya (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.051 |  |
| 2026-12-04 14:02:04 | Dunamale (Aththanagalu Oya) | 2.68 | 🟢 Normal | -0.061 |  |
| 2026-12-04 14:02:55 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.062 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)