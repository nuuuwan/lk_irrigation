# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_03:33:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,364 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 03:33:14 | Panadugama (Nilwala Ganga) | 4.20 | 🟢 Normal | -2.667 |  |
| 2026-12-10 03:32:47 | Panadugama (Nilwala Ganga) | 4.22 | 🟢 Normal | -2.667 |  |
| 2026-12-10 03:22:40 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-10 03:14:34 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | -0.034 |  |
| 2026-12-10 03:11:21 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-10 03:11:06 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | -0.017 |  |
| 2026-12-10 03:10:44 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.003 |  |
| 2026-12-10 03:09:09 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-10 03:09:07 | Nakkala (Kumbukkan Oya) | 2.30 | 🟢 Normal | -0.074 |  |
| 2026-12-10 03:09:05 | Moragaswewa (Deduru Oya) | 6.50 | 🟠 Minor Flood | -0.103 |  |
| 2026-12-10 03:08:54 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-10 03:07:39 | Kuda Oya (Kirindi Oya) | 1.87 | 🟢 Normal | -0.018 |  |
| 2026-12-10 03:07:36 | Thanamalwila (Kirindi Oya) | 1.74 | 🟢 Normal | -0.018 |  |
| 2026-12-10 03:06:57 | Horowpothana (Yan Oya) | 7.35 | 🟡 Alert | -0.047 |  |
| 2026-12-10 03:06:44 | Hanwella (Kelani Ganga) | 2.31 | 🟢 Normal | -0.035 |  |
| 2026-12-10 03:06:19 | Thaldena (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.021 |  |
| 2026-12-10 03:05:33 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:05:23 | Siyambalanduwa (Heda Oya) | 1.92 | 🟢 Normal | -0.030 |  |
| 2026-12-10 03:04:28 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | -0.098 |  |
| 2026-12-10 03:04:09 | Giriulla (Maha Oya) | 3.27 | 🟢 Normal | -0.039 |  |
| 2026-12-10 03:03:44 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.015 |  |
| 2026-12-10 03:03:18 | Badalgama (Maha Oya) | 4.23 | 🟢 Normal | -0.041 |  |
| 2026-12-10 03:03:16 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | -36.000 |  |
| 2026-12-10 03:03:15 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -36.000 |  |
| 2026-12-10 03:03:14 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | -36.000 |  |
| 2026-12-10 03:03:10 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:03:01 | Glencourse (Kelani Ganga) | 10.56 | 🟢 Normal | -0.134 |  |
| 2026-12-10 03:02:35 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-12-10 03:02:29 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | -0.021 |  |
| 2026-12-10 03:02:25 | Moraketiya (Walawe Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:01:54 | Dunamale (Aththanagalu Oya) | 2.23 | 🟢 Normal | -0.034 |  |
| 2026-12-10 03:01:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.72 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-10 03:01:45 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | -0.031 |  |
| 2026-12-10 03:01:33 | Moraketiya (Walawe Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:01:23 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:01:15 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-10 03:00:10 | Thawalama (Gin Ganga) | 1.77 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 03:09:05 | Moragaswewa (Deduru Oya) | 6.50 | 🟠 Minor Flood | -0.103 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-10 03:22:40 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-10 03:06:57 | Horowpothana (Yan Oya) | 7.35 | 🟡 Alert | -0.047 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-10 03:09:09 | Nagalagam Street (Kelani Ganga) | 0.85 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-10 03:01:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.72 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-10 03:11:21 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-10 03:03:10 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-10 02:05:10 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:01:23 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:01:15 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:02:25 | Moraketiya (Walawe Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:05:33 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:00:10 | Thawalama (Gin Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-10 03:10:44 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.003 |  |
| 2026-12-10 03:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-10 03:08:54 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-10 03:02:35 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.010 |  |
| 2026-12-10 03:03:44 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.015 |  |
| 2026-12-10 03:11:06 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | -0.017 |  |
| 2026-12-10 03:07:39 | Kuda Oya (Kirindi Oya) | 1.87 | 🟢 Normal | -0.018 |  |
| 2026-12-10 03:07:36 | Thanamalwila (Kirindi Oya) | 1.74 | 🟢 Normal | -0.018 |  |
| 2026-12-10 03:02:29 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | -0.021 |  |
| 2026-12-10 03:06:19 | Thaldena (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.021 |  |
| 2026-12-10 03:05:23 | Siyambalanduwa (Heda Oya) | 1.92 | 🟢 Normal | -0.030 |  |
| 2026-12-10 03:01:45 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | -0.031 |  |
| 2026-12-10 03:01:54 | Dunamale (Aththanagalu Oya) | 2.23 | 🟢 Normal | -0.034 |  |
| 2026-12-10 03:14:34 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | -0.034 |  |
| 2026-12-10 03:06:44 | Hanwella (Kelani Ganga) | 2.31 | 🟢 Normal | -0.035 |  |
| 2026-12-10 03:04:09 | Giriulla (Maha Oya) | 3.27 | 🟢 Normal | -0.039 |  |
| 2026-12-10 03:03:18 | Badalgama (Maha Oya) | 4.23 | 🟢 Normal | -0.041 |  |
| 2026-12-10 03:09:07 | Nakkala (Kumbukkan Oya) | 2.30 | 🟢 Normal | -0.074 |  |
| 2026-12-10 03:04:28 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | -0.098 |  |
| 2026-12-10 03:03:01 | Glencourse (Kelani Ganga) | 10.56 | 🟢 Normal | -0.134 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |
| 2026-12-10 03:33:14 | Panadugama (Nilwala Ganga) | 4.20 | 🟢 Normal | -2.667 |  |
| 2026-12-10 03:03:16 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)