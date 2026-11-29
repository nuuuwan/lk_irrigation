# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_19:24:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,125 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 19:24:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.60 | 🟢 Normal | -0.022 |  |
| 2026-11-29 19:20:19 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:19:27 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | -0.008 |  |
| 2026-11-29 19:14:37 | Dunamale (Aththanagalu Oya) | 2.70 | 🟢 Normal | -0.075 |  |
| 2026-11-29 19:13:11 | Thaldena (Mahaweli Ganga) | 0.51 | 🟢 Normal | -0.017 |  |
| 2026-11-29 19:09:18 | Magura (Kalu Ganga) | 2.78 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-11-29 19:06:38 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.029 |  |
| 2026-11-29 19:06:33 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | -0.009 |  |
| 2026-11-29 19:06:15 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:06:06 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-11-29 19:06:00 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.011 |  |
| 2026-11-29 19:05:47 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:05:41 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-29 19:05:38 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | -0.009 |  |
| 2026-11-29 19:05:15 | Kithulgala (Kelani Ganga) | 2.04 | 🟢 Normal | 0.374 | 🔺 Rising |
| 2026-11-29 19:05:09 | Glencourse (Kelani Ganga) | 10.11 | 🟢 Normal | -0.051 |  |
| 2026-11-29 19:04:40 | Panadugama (Nilwala Ganga) | 5.58 | 🟡 Alert | 0.485 | 🔺 Rising |
| 2026-11-29 19:04:35 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:04:16 | Baddegama (Gin Ganga) | 2.43 | 🟢 Normal | -0.051 |  |
| 2026-11-29 19:03:53 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-11-29 19:03:35 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.070 |  |
| 2026-11-29 19:03:27 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 19:03:25 | Urawa (Nilwala Ganga) | 3.09 | 🟡 Alert | -0.185 |  |
| 2026-11-29 19:03:12 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.039 |  |
| 2026-11-29 19:02:57 | Hanwella (Kelani Ganga) | 2.30 | 🟢 Normal | -0.079 |  |
| 2026-11-29 19:02:38 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-11-29 19:01:59 | Thanamalwila (Kirindi Oya) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-11-29 19:01:58 | Kuda Oya (Kirindi Oya) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:01:48 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:01:43 | Rathnapura (Kalu Ganga) | 2.49 | 🟢 Normal | -0.051 |  |
| 2026-11-29 19:01:35 | Giriulla (Maha Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-11-29 19:01:14 | Padiyathalawa (Maduru Oya) | 0.50 | 🟢 Normal | -0.011 |  |
| 2026-11-29 19:01:14 | Ellagawa (Kalu Ganga) | 6.60 | 🟢 Normal | -0.086 |  |
| 2026-11-29 19:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:00:45 | Pitabeddara (Nilwala Ganga) | 3.84 | 🟢 Normal | 0.373 | 🔺 Rising |
| 2026-11-29 19:00:26 | Manampitiya (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.041 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 19:04:40 | Panadugama (Nilwala Ganga) | 5.58 | 🟡 Alert | 0.485 | 🔺 Rising |
| 2026-11-29 19:03:25 | Urawa (Nilwala Ganga) | 3.09 | 🟡 Alert | -0.185 |  |
| 2026-11-29 19:05:15 | Kithulgala (Kelani Ganga) | 2.04 | 🟢 Normal | 0.374 | 🔺 Rising |
| 2026-11-29 19:00:45 | Pitabeddara (Nilwala Ganga) | 3.84 | 🟢 Normal | 0.373 | 🔺 Rising |
| 2026-11-29 19:09:18 | Magura (Kalu Ganga) | 2.78 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-11-29 19:02:38 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-11-29 19:06:06 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-11-29 19:03:27 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 19:05:41 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-29 19:01:48 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:20:19 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:04:35 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:05:47 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:06:15 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:01:58 | Kuda Oya (Kirindi Oya) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-11-29 19:19:27 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | -0.008 |  |
| 2026-11-29 19:05:38 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | -0.009 |  |
| 2026-11-29 19:06:33 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | -0.009 |  |
| 2026-11-29 19:01:59 | Thanamalwila (Kirindi Oya) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-11-29 19:03:53 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 19:01:35 | Giriulla (Maha Oya) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-29 19:01:14 | Padiyathalawa (Maduru Oya) | 0.50 | 🟢 Normal | -0.011 |  |
| 2026-11-29 19:06:00 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.011 |  |
| 2026-11-29 19:13:11 | Thaldena (Mahaweli Ganga) | 0.51 | 🟢 Normal | -0.017 |  |
| 2026-11-29 19:24:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.60 | 🟢 Normal | -0.022 |  |
| 2026-11-29 19:06:38 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.029 |  |
| 2026-11-29 19:03:12 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.039 |  |
| 2026-11-29 19:00:26 | Manampitiya (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.041 |  |
| 2026-11-29 19:01:43 | Rathnapura (Kalu Ganga) | 2.49 | 🟢 Normal | -0.051 |  |
| 2026-11-29 19:04:16 | Baddegama (Gin Ganga) | 2.43 | 🟢 Normal | -0.051 |  |
| 2026-11-29 19:05:09 | Glencourse (Kelani Ganga) | 10.11 | 🟢 Normal | -0.051 |  |
| 2026-11-29 19:03:35 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.070 |  |
| 2026-11-29 19:14:37 | Dunamale (Aththanagalu Oya) | 2.70 | 🟢 Normal | -0.075 |  |
| 2026-11-29 19:02:57 | Hanwella (Kelani Ganga) | 2.30 | 🟢 Normal | -0.079 |  |
| 2026-11-29 19:01:14 | Ellagawa (Kalu Ganga) | 6.60 | 🟢 Normal | -0.086 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)