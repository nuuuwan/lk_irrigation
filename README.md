# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_07:04:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,706 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Moragaswewa — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 07:04:10 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | -0.019 |  |
| 2026-12-08 07:03:53 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 07:03:40 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-08 07:03:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | -0.042 |  |
| 2026-12-08 07:03:21 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.152 |  |
| 2026-12-08 07:03:11 | Giriulla (Maha Oya) | 3.01 | 🟢 Normal | -0.112 |  |
| 2026-12-08 07:03:05 | Hanwella (Kelani Ganga) | 2.97 | 🟢 Normal | -0.109 |  |
| 2026-12-08 07:03:04 | Moragaswewa (Deduru Oya) | 5.12 | 🟡 Alert | -0.029 |  |
| 2026-12-08 07:02:57 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | -0.022 |  |
| 2026-12-08 07:02:50 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-08 07:02:14 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.031 |  |
| 2026-12-08 07:01:56 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-08 07:01:41 | Thaldena (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 07:00:58 | Manampitiya (Mahaweli Ganga) | 5.12 | 🟠 Minor Flood | -0.103 |  |
| 2026-12-08 07:00:33 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 07:00:22 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | -0.087 |  |
| 2026-12-08 06:37:32 | Galgamuwa (Mee Oya) | 4.15 | 🟢 Normal | 0.163 | 🔺 Rising |
| 2026-12-08 06:25:07 | Panadugama (Nilwala Ganga) | 5.45 | 🟡 Alert | -0.117 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 07:00:33 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 07:00:58 | Manampitiya (Mahaweli Ganga) | 5.12 | 🟠 Minor Flood | -0.103 |  |
| 2026-12-08 06:04:36 | Horowpothana (Yan Oya) | 6.70 | 🟡 Alert | 0.049 | 🔺 Rising |
| 2026-12-08 07:03:04 | Moragaswewa (Deduru Oya) | 5.12 | 🟡 Alert | -0.029 |  |
| 2026-12-08 06:25:07 | Panadugama (Nilwala Ganga) | 5.45 | 🟡 Alert | -0.117 |  |
| 2026-12-08 06:08:20 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.381 | 🔺 Rising |
| 2026-12-08 06:37:32 | Galgamuwa (Mee Oya) | 4.15 | 🟢 Normal | 0.163 | 🔺 Rising |
| 2026-12-08 06:07:27 | Holombuwa (Kelani Ganga) | 1.35 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-08 06:02:01 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-08 07:01:41 | Thaldena (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 07:03:53 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 07:02:50 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-08 06:02:57 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.000 |  |
| 2026-12-08 06:04:18 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-08 06:03:37 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-08 06:17:11 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-08 06:03:14 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | -0.010 |  |
| 2026-12-08 06:03:45 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-08 07:03:40 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-08 06:04:28 | Siyambalanduwa (Heda Oya) | 1.78 | 🟢 Normal | -0.019 |  |
| 2026-12-08 07:04:10 | Nawalapitiya (Mahaweli Ganga) | 1.41 | 🟢 Normal | -0.019 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-08 07:01:56 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-08 06:02:38 | Dunamale (Aththanagalu Oya) | 2.13 | 🟢 Normal | -0.021 |  |
| 2026-12-08 07:02:57 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | -0.022 |  |
| 2026-12-08 06:02:06 | Pitabeddara (Nilwala Ganga) | 1.53 | 🟢 Normal | -0.030 |  |
| 2026-12-08 07:02:14 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.031 |  |
| 2026-12-08 07:03:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | -0.042 |  |
| 2026-12-08 06:04:42 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | -0.044 |  |
| 2026-12-08 06:01:30 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | -0.050 |  |
| 2026-12-08 06:05:17 | Glencourse (Kelani Ganga) | 10.91 | 🟢 Normal | -0.068 |  |
| 2026-12-08 06:04:35 | Peradeniya (Mahaweli Ganga) | 3.21 | 🟢 Normal | -0.077 |  |
| 2026-12-08 07:00:22 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | -0.087 |  |
| 2026-12-08 07:03:05 | Hanwella (Kelani Ganga) | 2.97 | 🟢 Normal | -0.109 |  |
| 2026-12-08 07:03:11 | Giriulla (Maha Oya) | 3.01 | 🟢 Normal | -0.112 |  |
| 2026-12-08 06:07:19 | Badalgama (Maha Oya) | 4.20 | 🟢 Normal | -0.119 |  |
| 2026-12-08 07:03:21 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.152 |  |
| 2026-12-08 06:03:01 | Weraganthota (Mahaweli Ganga) | 0.71 | 🟢 Normal | -0.198 |  |
| 2026-12-08 06:05:52 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | -1.886 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)