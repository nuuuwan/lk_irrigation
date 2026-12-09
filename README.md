# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_12:15:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,824 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🔴 Padiyathalawa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 12:15:15 | Thalgahagoda (Nilwala Ganga) | 1.63 | 🟡 Alert | -0.010 |  |
| 2026-12-09 12:14:43 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:10:20 | Padiyathalawa (Maduru Oya) | 6.55 | 🔴 Major Flood | -0.232 |  |
| 2026-12-09 12:09:49 | Baddegama (Gin Ganga) | 1.60 | 🟢 Normal | -0.019 |  |
| 2026-12-09 12:09:24 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:07:58 | Galgamuwa (Mee Oya) | 5.72 | 🟡 Alert | -0.102 |  |
| 2026-12-09 12:07:28 | Holombuwa (Kelani Ganga) | 1.56 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-09 12:07:06 | Glencourse (Kelani Ganga) | 10.96 | 🟢 Normal | -0.059 |  |
| 2026-12-09 12:05:56 | Badalgama (Maha Oya) | 4.53 | 🟢 Normal | -0.043 |  |
| 2026-12-09 12:05:20 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-09 12:05:15 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-09 12:04:58 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:04:35 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | -0.020 |  |
| 2026-12-09 12:04:21 | Pitabeddara (Nilwala Ganga) | 1.49 | 🟢 Normal | -0.020 |  |
| 2026-12-09 12:04:16 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.019 |  |
| 2026-12-09 12:04:15 | Siyambalanduwa (Heda Oya) | 2.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 12:03:58 | Hanwella (Kelani Ganga) | 2.89 | 🟢 Normal | -0.049 |  |
| 2026-12-09 12:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | -0.020 |  |
| 2026-12-09 12:03:41 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-09 12:03:41 | Dunamale (Aththanagalu Oya) | 2.58 | 🟢 Normal | -0.019 |  |
| 2026-12-09 12:03:19 | Thaldena (Mahaweli Ganga) | 2.19 | 🟢 Normal | -0.106 |  |
| 2026-12-09 12:03:16 | Weraganthota (Mahaweli Ganga) | 4.88 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-09 12:03:03 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:02:56 | Peradeniya (Mahaweli Ganga) | 4.10 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:02:50 | Giriulla (Maha Oya) | 3.78 | 🟢 Normal | -0.010 |  |
| 2026-12-09 12:02:37 | Panadugama (Nilwala Ganga) | 4.60 | 🟢 Normal | -0.051 |  |
| 2026-12-09 12:02:31 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:02:28 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:02:24 | Katharagama (Menik Ganga) | 1.64 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-09 12:02:16 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -0.060 |  |
| 2026-12-09 12:02:14 | Manampitiya (Mahaweli Ganga) | 5.58 | 🟠 Minor Flood | 0.030 | 🔺 Rising |
| 2026-12-09 12:02:01 | Nakkala (Kumbukkan Oya) | 3.28 | 🟢 Normal | 0.260 | 🔺 Rising |
| 2026-12-09 12:01:59 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:01:58 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-09 12:01:35 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.050 |  |
| 2026-12-09 12:01:05 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 12:00:52 | Moragaswewa (Deduru Oya) | 8.00 | 🔴 Major Flood | 0.000 |  |
| 2026-12-09 12:00:49 | Horowpothana (Yan Oya) | 7.38 | 🟡 Alert | 0.033 | 🔺 Rising |
| 2026-12-09 12:00:46 | Thanthirimale (Malwathu Oya) | 5.09 | 🟡 Alert | 0.090 | 🔺 Rising |
| 2026-12-09 11:38:32 | Galgamuwa (Mee Oya) | 5.77 | 🟡 Alert | -0.102 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 12:00:52 | Moragaswewa (Deduru Oya) | 8.00 | 🔴 Major Flood | 0.000 |  |
| 2026-12-09 12:10:20 | Padiyathalawa (Maduru Oya) | 6.55 | 🔴 Major Flood | -0.232 |  |
| 2026-12-09 12:02:14 | Manampitiya (Mahaweli Ganga) | 5.58 | 🟠 Minor Flood | 0.030 | 🔺 Rising |
| 2026-12-09 12:00:46 | Thanthirimale (Malwathu Oya) | 5.09 | 🟡 Alert | 0.090 | 🔺 Rising |
| 2026-12-09 12:00:49 | Horowpothana (Yan Oya) | 7.38 | 🟡 Alert | 0.033 | 🔺 Rising |
| 2026-12-09 12:15:15 | Thalgahagoda (Nilwala Ganga) | 1.63 | 🟡 Alert | -0.010 |  |
| 2026-12-09 12:07:58 | Galgamuwa (Mee Oya) | 5.72 | 🟡 Alert | -0.102 |  |
| 2026-12-09 12:02:01 | Nakkala (Kumbukkan Oya) | 3.28 | 🟢 Normal | 0.260 | 🔺 Rising |
| 2026-12-09 12:05:15 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-09 12:03:16 | Weraganthota (Mahaweli Ganga) | 4.88 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-09 12:01:58 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-09 12:03:41 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-09 12:02:24 | Katharagama (Menik Ganga) | 1.64 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-09 12:01:05 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 12:07:28 | Holombuwa (Kelani Ganga) | 1.56 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-09 12:04:15 | Siyambalanduwa (Heda Oya) | 2.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 12:04:58 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:01:59 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:02:31 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:03:03 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:02:56 | Peradeniya (Mahaweli Ganga) | 4.10 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:14:43 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:09:24 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-09 12:05:20 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-09 12:02:50 | Giriulla (Maha Oya) | 3.78 | 🟢 Normal | -0.010 |  |
| 2026-12-09 11:03:03 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.011 |  |
| 2026-12-09 12:09:49 | Baddegama (Gin Ganga) | 1.60 | 🟢 Normal | -0.019 |  |
| 2026-12-09 12:04:16 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.019 |  |
| 2026-12-09 12:03:41 | Dunamale (Aththanagalu Oya) | 2.58 | 🟢 Normal | -0.019 |  |
| 2026-12-09 12:04:35 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | -0.020 |  |
| 2026-12-09 12:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | -0.020 |  |
| 2026-12-09 12:04:21 | Pitabeddara (Nilwala Ganga) | 1.49 | 🟢 Normal | -0.020 |  |
| 2026-12-09 12:05:56 | Badalgama (Maha Oya) | 4.53 | 🟢 Normal | -0.043 |  |
| 2026-12-09 12:03:58 | Hanwella (Kelani Ganga) | 2.89 | 🟢 Normal | -0.049 |  |
| 2026-12-09 12:01:35 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.050 |  |
| 2026-12-09 12:02:37 | Panadugama (Nilwala Ganga) | 4.60 | 🟢 Normal | -0.051 |  |
| 2026-12-09 12:07:06 | Glencourse (Kelani Ganga) | 10.96 | 🟢 Normal | -0.059 |  |
| 2026-12-09 12:02:16 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -0.060 |  |
| 2026-12-09 12:03:19 | Thaldena (Mahaweli Ganga) | 2.19 | 🟢 Normal | -0.106 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)