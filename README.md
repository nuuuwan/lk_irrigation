# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_03:02:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,444 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **9** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 03:02:54 | Dunamale (Aththanagalu Oya) | 2.70 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-09 03:02:53 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.011 |  |
| 2026-12-09 03:02:36 | Panadugama (Nilwala Ganga) | 4.89 | 🟢 Normal | -0.021 |  |
| 2026-12-09 03:01:35 | Moragaswewa (Deduru Oya) | 7.25 | 🔴 Major Flood | 0.052 | 🔺 Rising |
| 2026-12-09 03:01:05 | Peradeniya (Mahaweli Ganga) | 4.79 | 🟢 Normal | -0.139 |  |
| 2026-12-09 03:00:57 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-09 03:00:47 | Moraketiya (Walawe Ganga) | 2.25 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-09 03:00:22 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-12-09 02:50:31 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 03:01:35 | Moragaswewa (Deduru Oya) | 7.25 | 🔴 Major Flood | 0.052 | 🔺 Rising |
| 2026-12-09 02:11:51 | Manampitiya (Mahaweli Ganga) | 5.45 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-09 03:00:57 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-09 02:03:29 | Horowpothana (Yan Oya) | 7.16 | 🟡 Alert | 0.000 |  |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-09 02:03:36 | Nakkala (Kumbukkan Oya) | 3.62 | 🟢 Normal | 0.309 | 🔺 Rising |
| 2026-12-09 02:07:48 | Badalgama (Maha Oya) | 4.45 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-09 02:02:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-09 01:02:57 | Thanamalwila (Kirindi Oya) | 2.12 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-09 03:02:54 | Dunamale (Aththanagalu Oya) | 2.70 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-09 02:00:21 | Glencourse (Kelani Ganga) | 11.30 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-09 02:10:23 | Rathnapura (Kalu Ganga) | 2.20 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-09 02:08:50 | Giriulla (Maha Oya) | 4.37 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-09 01:40:06 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-09 03:00:47 | Moraketiya (Walawe Ganga) | 2.25 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-09 02:03:54 | Ellagawa (Kalu Ganga) | 5.46 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 00:02:08 | Yaka Wewa (Ma Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 02:11:45 | Hanwella (Kelani Ganga) | 2.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 00:04:57 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-09 02:09:03 | Katharagama (Menik Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-09 02:50:31 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | 0.000 |  |
| 2026-12-09 01:04:59 | Urawa (Nilwala Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-09 00:15:03 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.009 |  |
| 2026-12-09 02:08:18 | Norwood (Kelani Ganga) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-09 03:00:22 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-12-09 03:02:53 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.011 |  |
| 2026-12-09 00:07:06 | Pitabeddara (Nilwala Ganga) | 1.64 | 🟢 Normal | -0.018 |  |
| 2026-12-09 03:02:36 | Panadugama (Nilwala Ganga) | 4.89 | 🟢 Normal | -0.021 |  |
| 2026-12-09 02:18:20 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | -0.024 |  |
| 2026-12-09 02:05:10 | Deraniyagala (Kelani Ganga) | 0.97 | 🟢 Normal | -0.039 |  |
| 2026-12-09 02:02:05 | Thaldena (Mahaweli Ganga) | 1.84 | 🟢 Normal | -0.061 |  |
| 2026-12-09 02:01:34 | Wellawaya (Kirindi Oya) | 1.62 | 🟢 Normal | -0.088 |  |
| 2026-12-09 02:02:35 | Siyambalanduwa (Heda Oya) | 2.35 | 🟢 Normal | -0.090 |  |
| 2026-12-09 03:01:05 | Peradeniya (Mahaweli Ganga) | 4.79 | 🟢 Normal | -0.139 |  |
| 2026-12-09 02:03:42 | Padiyathalawa (Maduru Oya) | 3.81 | 🟢 Normal | -0.209 |  |
| 2026-12-09 02:05:29 | Holombuwa (Kelani Ganga) | 1.82 | 🟢 Normal | -0.441 |  |
| 2026-12-09 02:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.81 | 🟢 Normal | -0.459 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)