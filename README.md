# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_05:03:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,524 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 05:03:00 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-09 05:02:52 | Thanamalwila (Kirindi Oya) | 1.90 | 🟢 Normal | -0.110 |  |
| 2026-12-09 05:02:49 | Panadugama (Nilwala Ganga) | 4.83 | 🟢 Normal | -0.043 |  |
| 2026-12-09 05:02:36 | Katharagama (Menik Ganga) | 1.80 | 🟢 Normal | -0.032 |  |
| 2026-12-09 05:02:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 05:02:27 | Norwood (Kelani Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-09 05:02:21 | Manampitiya (Mahaweli Ganga) | 5.47 | 🟠 Minor Flood | 0.024 | 🔺 Rising |
| 2026-12-09 05:01:58 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-09 05:01:37 | Urawa (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.035 |  |
| 2026-12-09 05:01:22 | Moragaswewa (Deduru Oya) | 7.50 | 🔴 Major Flood | 0.101 | 🔺 Rising |
| 2026-12-09 05:01:06 | Glencourse (Kelani Ganga) | 11.35 | 🟢 Normal | -0.020 |  |
| 2026-12-09 05:00:50 | Wellawaya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-09 04:56:06 | Rathnapura (Kalu Ganga) | 2.20 | 🟢 Normal | -0.013 |  |
| 2026-12-09 04:44:38 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-09 04:39:37 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-09 04:25:23 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.080 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 05:01:22 | Moragaswewa (Deduru Oya) | 7.50 | 🔴 Major Flood | 0.101 | 🔺 Rising |
| 2026-12-09 05:02:21 | Manampitiya (Mahaweli Ganga) | 5.47 | 🟠 Minor Flood | 0.024 | 🔺 Rising |
| 2026-12-09 04:39:37 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-09 04:02:38 | Horowpothana (Yan Oya) | 7.17 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-09 05:00:50 | Wellawaya (Kirindi Oya) | 1.65 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-09 04:05:52 | Badalgama (Maha Oya) | 4.71 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-09 04:07:10 | Hanwella (Kelani Ganga) | 2.86 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-09 05:03:00 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-09 04:03:15 | Moraketiya (Walawe Ganga) | 2.30 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-09 04:03:18 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-09 04:02:39 | Thaldena (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 04:03:35 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 05:02:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 04:04:51 | Dunamale (Aththanagalu Oya) | 2.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 04:10:55 | Baddegama (Gin Ganga) | 1.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 05:01:58 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-09 04:15:01 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-09 05:02:27 | Norwood (Kelani Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-09 04:02:32 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-09 04:44:38 | Kuda Oya (Kirindi Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-09 03:06:07 | Pitabeddara (Nilwala Ganga) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-09 04:56:06 | Rathnapura (Kalu Ganga) | 2.20 | 🟢 Normal | -0.013 |  |
| 2026-12-09 05:01:06 | Glencourse (Kelani Ganga) | 11.35 | 🟢 Normal | -0.020 |  |
| 2026-12-09 04:16:11 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.032 |  |
| 2026-12-09 05:02:36 | Katharagama (Menik Ganga) | 1.80 | 🟢 Normal | -0.032 |  |
| 2026-12-09 05:01:37 | Urawa (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.035 |  |
| 2026-12-09 04:22:30 | Nawalapitiya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.041 |  |
| 2026-12-09 05:02:49 | Panadugama (Nilwala Ganga) | 4.83 | 🟢 Normal | -0.043 |  |
| 2026-12-09 04:11:37 | Holombuwa (Kelani Ganga) | 1.74 | 🟢 Normal | -0.043 |  |
| 2026-12-09 04:09:46 | Siyambalanduwa (Heda Oya) | 2.18 | 🟢 Normal | -0.045 |  |
| 2026-12-09 04:02:23 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | -0.064 |  |
| 2026-12-09 05:02:52 | Thanamalwila (Kirindi Oya) | 1.90 | 🟢 Normal | -0.110 |  |
| 2026-12-09 04:06:46 | Giriulla (Maha Oya) | 4.16 | 🟢 Normal | -0.154 |  |
| 2026-12-09 04:04:06 | Peradeniya (Mahaweli Ganga) | 4.60 | 🟢 Normal | -0.181 |  |
| 2026-12-09 04:04:00 | Nakkala (Kumbukkan Oya) | 3.55 | 🟢 Normal | -0.212 |  |
| 2026-12-09 04:09:13 | Padiyathalawa (Maduru Oya) | 3.10 | 🟢 Normal | -0.321 |  |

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

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)