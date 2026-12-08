# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_04:03:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,488 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **11** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 04:03:18 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-09 04:03:15 | Moraketiya (Walawe Ganga) | 2.30 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-09 04:02:40 | Thanamalwila (Kirindi Oya) | 2.01 | 🟢 Normal | -0.063 |  |
| 2026-12-09 04:02:39 | Thaldena (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 04:02:38 | Horowpothana (Yan Oya) | 7.17 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-09 04:02:32 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-09 04:02:23 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | -0.064 |  |
| 2026-12-09 04:01:52 | Moragaswewa (Deduru Oya) | 7.40 | 🔴 Major Flood | 0.149 | 🔺 Rising |
| 2026-12-09 04:01:25 | Wellawaya (Kirindi Oya) | 1.46 | 🟢 Normal | -0.022 |  |
| 2026-12-09 04:01:07 | Glencourse (Kelani Ganga) | 11.37 | 🟢 Normal | 0.000 |  |
| 2026-12-09 04:01:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.93 | 🟢 Normal | 0.012 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 04:01:52 | Moragaswewa (Deduru Oya) | 7.40 | 🔴 Major Flood | 0.149 | 🔺 Rising |
| 2026-12-09 03:04:20 | Manampitiya (Mahaweli Ganga) | 5.46 | 🟠 Minor Flood | 0.011 | 🔺 Rising |
| 2026-12-09 03:00:57 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-09 04:02:38 | Horowpothana (Yan Oya) | 7.17 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-09 03:08:46 | Baddegama (Gin Ganga) | 1.76 | 🟢 Normal | 2.400 | 🔺 Rising |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-09 03:09:00 | Badalgama (Maha Oya) | 4.60 | 🟢 Normal | 0.147 | 🔺 Rising |
| 2026-12-09 03:04:33 | Nakkala (Kumbukkan Oya) | 3.76 | 🟢 Normal | 0.138 | 🔺 Rising |
| 2026-12-09 03:04:41 | Hanwella (Kelani Ganga) | 2.76 | 🟢 Normal | 0.113 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-09 03:02:54 | Dunamale (Aththanagalu Oya) | 2.70 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-09 04:03:15 | Moraketiya (Walawe Ganga) | 2.30 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-09 04:03:18 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-09 04:02:39 | Thaldena (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 03:19:03 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 03:21:35 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-09 04:01:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.93 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-09 03:06:30 | Rathnapura (Kalu Ganga) | 2.21 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-09 04:02:32 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-09 04:01:07 | Glencourse (Kelani Ganga) | 11.37 | 🟢 Normal | 0.000 |  |
| 2026-12-09 03:05:01 | Katharagama (Menik Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-09 03:04:02 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | -0.003 |  |
| 2026-12-09 03:09:09 | Urawa (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-09 03:06:07 | Pitabeddara (Nilwala Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-09 03:00:22 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | -0.010 |  |
| 2026-12-09 03:02:53 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.011 |  |
| 2026-12-09 03:02:36 | Panadugama (Nilwala Ganga) | 4.89 | 🟢 Normal | -0.021 |  |
| 2026-12-09 03:04:11 | Norwood (Kelani Ganga) | 1.03 | 🟢 Normal | -0.021 |  |
| 2026-12-09 04:01:25 | Wellawaya (Kirindi Oya) | 1.46 | 🟢 Normal | -0.022 |  |
| 2026-12-09 03:15:53 | Holombuwa (Kelani Ganga) | 1.78 | 🟢 Normal | -0.034 |  |
| 2026-12-09 03:09:12 | Nawalapitiya (Mahaweli Ganga) | 1.75 | 🟢 Normal | -0.053 |  |
| 2026-12-09 03:04:18 | Giriulla (Maha Oya) | 4.32 | 🟢 Normal | -0.054 |  |
| 2026-12-09 04:02:40 | Thanamalwila (Kirindi Oya) | 2.01 | 🟢 Normal | -0.063 |  |
| 2026-12-09 04:02:23 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | -0.064 |  |
| 2026-12-09 03:03:30 | Siyambalanduwa (Heda Oya) | 2.23 | 🟢 Normal | -0.118 |  |
| 2026-12-09 03:01:05 | Peradeniya (Mahaweli Ganga) | 4.79 | 🟢 Normal | -0.139 |  |
| 2026-12-09 03:03:45 | Padiyathalawa (Maduru Oya) | 3.45 | 🟢 Normal | -0.360 |  |
| 2026-12-09 03:04:08 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | -72.000 |  |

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

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)