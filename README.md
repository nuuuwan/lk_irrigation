# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_04:33:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,612 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 04:33:47 | Manampitiya (Mahaweli Ganga) | 5.25 | 🟠 Minor Flood | -0.015 |  |
| 2026-12-08 04:18:17 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | -0.115 |  |
| 2026-12-08 04:18:14 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 04:16:39 | Dunamale (Aththanagalu Oya) | 2.17 | 🟢 Normal | -0.024 |  |
| 2026-12-08 04:14:29 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 04:14:19 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-08 04:12:18 | Thaldena (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.034 |  |
| 2026-12-08 04:11:40 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | -0.045 |  |
| 2026-12-08 04:10:34 | Panadugama (Nilwala Ganga) | 5.55 | 🟡 Alert | -0.024 |  |
| 2026-12-08 04:08:02 | Holombuwa (Kelani Ganga) | 1.29 | 🟢 Normal | -0.110 |  |
| 2026-12-08 04:07:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.82 | 🟢 Normal | -0.169 |  |
| 2026-12-08 04:07:09 | Badalgama (Maha Oya) | 4.52 | 🟢 Normal | -0.132 |  |
| 2026-12-08 04:06:25 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-12-08 04:05:43 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.019 |  |
| 2026-12-08 04:05:25 | Baddegama (Gin Ganga) | 2.26 | 🟢 Normal | -0.020 |  |
| 2026-12-08 04:04:56 | Horowpothana (Yan Oya) | 6.64 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-08 04:04:49 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.331 |  |
| 2026-12-08 04:04:05 | Nakkala (Kumbukkan Oya) | 2.86 | 🟢 Normal | -0.010 |  |
| 2026-12-08 04:03:57 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-08 04:03:46 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | -0.020 |  |
| 2026-12-08 04:03:44 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.041 |  |
| 2026-12-08 04:03:34 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.150 |  |
| 2026-12-08 04:03:19 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-08 04:03:11 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.108 |  |
| 2026-12-08 04:02:56 | Giriulla (Maha Oya) | 3.34 | 🟢 Normal | -0.041 |  |
| 2026-12-08 04:02:32 | Hanwella (Kelani Ganga) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-08 04:02:12 | Pitabeddara (Nilwala Ganga) | 1.59 | 🟢 Normal | -0.060 |  |
| 2026-12-08 04:02:03 | Nawalapitiya (Mahaweli Ganga) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-08 04:01:50 | Moragaswewa (Deduru Oya) | 5.10 | 🟡 Alert | 0.022 | 🔺 Rising |
| 2026-12-08 04:01:42 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | -0.056 |  |
| 2026-12-08 04:01:34 | Moraketiya (Walawe Ganga) | 2.75 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-08 04:01:29 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | -0.148 |  |
| 2026-12-08 04:00:55 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 03:02:41 | Thalgahagoda (Nilwala Ganga) | 1.73 | 🟠 Minor Flood | 0.024 | 🔺 Rising |
| 2026-12-08 04:33:47 | Manampitiya (Mahaweli Ganga) | 5.25 | 🟠 Minor Flood | -0.015 |  |
| 2026-12-08 04:01:50 | Moragaswewa (Deduru Oya) | 5.10 | 🟡 Alert | 0.022 | 🔺 Rising |
| 2026-12-08 04:04:56 | Horowpothana (Yan Oya) | 6.64 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-08 04:10:34 | Panadugama (Nilwala Ganga) | 5.55 | 🟡 Alert | -0.024 |  |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-08 04:03:19 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-08 03:12:11 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-08 04:14:29 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 04:01:34 | Moraketiya (Walawe Ganga) | 2.75 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-08 04:18:14 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 04:02:32 | Hanwella (Kelani Ganga) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-08 04:03:57 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:08:41 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-08 04:14:19 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-08 04:04:05 | Nakkala (Kumbukkan Oya) | 2.86 | 🟢 Normal | -0.010 |  |
| 2026-12-08 04:06:25 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-12-08 04:02:03 | Nawalapitiya (Mahaweli Ganga) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-08 04:00:55 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | -0.011 |  |
| 2026-12-08 04:05:43 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | -0.019 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-08 04:05:25 | Baddegama (Gin Ganga) | 2.26 | 🟢 Normal | -0.020 |  |
| 2026-12-08 04:03:46 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | -0.020 |  |
| 2026-12-08 04:16:39 | Dunamale (Aththanagalu Oya) | 2.17 | 🟢 Normal | -0.024 |  |
| 2026-12-08 04:12:18 | Thaldena (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.034 |  |
| 2026-12-08 04:02:56 | Giriulla (Maha Oya) | 3.34 | 🟢 Normal | -0.041 |  |
| 2026-12-08 04:03:44 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.041 |  |
| 2026-12-08 04:11:40 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | -0.045 |  |
| 2026-12-08 04:01:42 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | -0.056 |  |
| 2026-12-08 04:02:12 | Pitabeddara (Nilwala Ganga) | 1.59 | 🟢 Normal | -0.060 |  |
| 2026-12-08 04:03:11 | Peradeniya (Mahaweli Ganga) | 3.40 | 🟢 Normal | -0.108 |  |
| 2026-12-08 04:08:02 | Holombuwa (Kelani Ganga) | 1.29 | 🟢 Normal | -0.110 |  |
| 2026-12-08 04:18:17 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | -0.115 |  |
| 2026-12-08 04:07:09 | Badalgama (Maha Oya) | 4.52 | 🟢 Normal | -0.132 |  |
| 2026-12-08 04:01:29 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | -0.148 |  |
| 2026-12-08 04:03:34 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.150 |  |
| 2026-12-08 04:07:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.82 | 🟢 Normal | -0.169 |  |
| 2026-12-08 04:04:49 | Padiyathalawa (Maduru Oya) | 1.60 | 🟢 Normal | -0.331 |  |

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)