# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_13:14:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,963 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 13:14:22 | Pitabeddara (Nilwala Ganga) | 1.63 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-08 13:12:50 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 13:11:13 | Thanthirimale (Malwathu Oya) | 3.71 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-08 13:11:09 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | -0.017 |  |
| 2026-12-08 13:10:23 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:09:52 | Thalgahagoda (Nilwala Ganga) | 1.75 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 13:09:20 | Baddegama (Gin Ganga) | 1.98 | 🟢 Normal | -0.029 |  |
| 2026-12-08 13:08:40 | Horowpothana (Yan Oya) | 6.96 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-08 13:08:21 | Galgamuwa (Mee Oya) | 4.63 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-08 13:06:02 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:05:59 | Badalgama (Maha Oya) | 3.83 | 🟢 Normal | -0.020 |  |
| 2026-12-08 13:05:46 | Thaldena (Mahaweli Ganga) | 1.54 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-08 13:05:38 | Kuda Oya (Kirindi Oya) | 1.74 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 13:05:32 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-08 13:05:29 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-08 13:05:23 | Moragaswewa (Deduru Oya) | 5.69 | 🟡 Alert | 0.113 | 🔺 Rising |
| 2026-12-08 13:05:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-08 13:05:16 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-08 13:05:07 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:04:58 | Ellagawa (Kalu Ganga) | 5.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 13:04:38 | Katharagama (Menik Ganga) | 0.95 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-08 13:04:13 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-08 13:04:01 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 13:03:49 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 13:03:46 | Glencourse (Kelani Ganga) | 10.56 | 🟢 Normal | -0.055 |  |
| 2026-12-08 13:03:44 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.020 |  |
| 2026-12-08 13:03:16 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-08 13:03:11 | Padiyathalawa (Maduru Oya) | 2.28 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-08 13:03:10 | Hanwella (Kelani Ganga) | 2.59 | 🟢 Normal | -0.060 |  |
| 2026-12-08 13:02:45 | Giriulla (Maha Oya) | 2.82 | 🟢 Normal | -0.030 |  |
| 2026-12-08 13:02:43 | Peradeniya (Mahaweli Ganga) | 3.55 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-08 13:02:30 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | 0.185 | 🔺 Rising |
| 2026-12-08 13:02:26 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:02:15 | Siyambalanduwa (Heda Oya) | 1.90 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-08 13:01:31 | Moraketiya (Walawe Ganga) | 1.98 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 13:01:17 | Thalgahagoda (Nilwala Ganga) | 1.75 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 13:01:11 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | -0.021 |  |
| 2026-12-08 13:01:00 | Weraganthota (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.515 | 🔺 Rising |
| 2026-12-08 13:00:18 | Nagalagam Street (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 13:09:52 | Thalgahagoda (Nilwala Ganga) | 1.75 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 09:06:35 | Manampitiya (Mahaweli Ganga) | 5.05 | 🟠 Minor Flood | -0.030 |  |
| 2026-12-08 13:05:23 | Moragaswewa (Deduru Oya) | 5.69 | 🟡 Alert | 0.113 | 🔺 Rising |
| 2026-12-08 13:08:40 | Horowpothana (Yan Oya) | 6.96 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-08 13:01:11 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | -0.021 |  |
| 2026-12-08 13:01:00 | Weraganthota (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.515 | 🔺 Rising |
| 2026-12-08 13:02:30 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | 0.185 | 🔺 Rising |
| 2026-12-08 13:02:15 | Siyambalanduwa (Heda Oya) | 1.90 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-08 13:03:11 | Padiyathalawa (Maduru Oya) | 2.28 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-08 13:04:38 | Katharagama (Menik Ganga) | 0.95 | 🟢 Normal | 0.115 | 🔺 Rising |
| 2026-12-08 13:04:13 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-08 13:05:46 | Thaldena (Mahaweli Ganga) | 1.54 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-08 13:11:13 | Thanthirimale (Malwathu Oya) | 3.71 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-08 13:02:43 | Peradeniya (Mahaweli Ganga) | 3.55 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-08 13:08:21 | Galgamuwa (Mee Oya) | 4.63 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-08 13:05:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-08 13:05:29 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-08 13:05:16 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-08 13:01:31 | Moraketiya (Walawe Ganga) | 1.98 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 13:04:01 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 13:12:50 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 13:05:38 | Kuda Oya (Kirindi Oya) | 1.74 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 13:14:22 | Pitabeddara (Nilwala Ganga) | 1.63 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-08 13:03:49 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 13:04:58 | Ellagawa (Kalu Ganga) | 5.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 13:06:02 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:10:23 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:00:18 | Nagalagam Street (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:05:07 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:02:26 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:03:16 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-08 13:05:32 | Magura (Kalu Ganga) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-08 13:11:09 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | -0.017 |  |
| 2026-12-08 13:05:59 | Badalgama (Maha Oya) | 3.83 | 🟢 Normal | -0.020 |  |
| 2026-12-08 13:03:44 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.020 |  |
| 2026-12-08 13:09:20 | Baddegama (Gin Ganga) | 1.98 | 🟢 Normal | -0.029 |  |
| 2026-12-08 13:02:45 | Giriulla (Maha Oya) | 2.82 | 🟢 Normal | -0.030 |  |
| 2026-12-08 13:03:46 | Glencourse (Kelani Ganga) | 10.56 | 🟢 Normal | -0.055 |  |
| 2026-12-08 13:03:10 | Hanwella (Kelani Ganga) | 2.59 | 🟢 Normal | -0.060 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)