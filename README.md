# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_11:20:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,885 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 11:20:58 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | -0.008 |  |
| 2026-12-08 11:16:18 | Horowpothana (Yan Oya) | 6.92 | 🟡 Alert | 0.044 | 🔺 Rising |
| 2026-12-08 11:14:28 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-08 11:13:38 | Baddegama (Gin Ganga) | 2.05 | 🟢 Normal | -0.017 |  |
| 2026-12-08 11:11:14 | Panadugama (Nilwala Ganga) | 5.18 | 🟡 Alert | -0.026 |  |
| 2026-12-08 11:09:20 | Katharagama (Menik Ganga) | 0.75 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-08 11:08:52 | Giriulla (Maha Oya) | 2.85 | 🟢 Normal | -0.018 |  |
| 2026-12-08 11:08:49 | Galgamuwa (Mee Oya) | 4.50 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-08 11:06:54 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-08 11:06:50 | Magura (Kalu Ganga) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:06:21 | Padiyathalawa (Maduru Oya) | 2.43 | 🟢 Normal | -0.448 |  |
| 2026-12-08 11:06:00 | Glencourse (Kelani Ganga) | 10.65 | 🟢 Normal | -0.051 |  |
| 2026-12-08 11:05:39 | Badalgama (Maha Oya) | 3.89 | 🟢 Normal | -0.078 |  |
| 2026-12-08 11:05:07 | Thanthirimale (Malwathu Oya) | 3.36 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-08 11:05:04 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:04:02 | Pitabeddara (Nilwala Ganga) | 1.61 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 11:03:48 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | -0.092 |  |
| 2026-12-08 11:03:46 | Hanwella (Kelani Ganga) | 2.71 | 🟢 Normal | -0.061 |  |
| 2026-12-08 11:03:32 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 11:03:28 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:03:28 | Ellagawa (Kalu Ganga) | 5.36 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:03:15 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 11:03:05 | Weraganthota (Mahaweli Ganga) | 0.34 | 🟢 Normal | -0.077 |  |
| 2026-12-08 11:02:43 | Thaldena (Mahaweli Ganga) | 1.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 11:02:35 | Peradeniya (Mahaweli Ganga) | 3.42 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-08 11:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:02:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.82 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-08 11:02:07 | Nakkala (Kumbukkan Oya) | 1.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 11:01:59 | Moragaswewa (Deduru Oya) | 5.45 | 🟡 Alert | 0.145 | 🔺 Rising |
| 2026-12-08 11:01:57 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.031 |  |
| 2026-12-08 11:01:52 | Siyambalanduwa (Heda Oya) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:01:37 | Holombuwa (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:28 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:01:22 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:09 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 11:01:01 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:00:58 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.060 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 11:01:09 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 09:06:35 | Manampitiya (Mahaweli Ganga) | 5.05 | 🟠 Minor Flood | -0.030 |  |
| 2026-12-08 11:01:59 | Moragaswewa (Deduru Oya) | 5.45 | 🟡 Alert | 0.145 | 🔺 Rising |
| 2026-12-08 11:16:18 | Horowpothana (Yan Oya) | 6.92 | 🟡 Alert | 0.044 | 🔺 Rising |
| 2026-12-08 11:11:14 | Panadugama (Nilwala Ganga) | 5.18 | 🟡 Alert | -0.026 |  |
| 2026-12-08 11:06:54 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-08 11:05:07 | Thanthirimale (Malwathu Oya) | 3.36 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-08 11:02:35 | Peradeniya (Mahaweli Ganga) | 3.42 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-08 11:09:20 | Katharagama (Menik Ganga) | 0.75 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-08 11:08:49 | Galgamuwa (Mee Oya) | 4.50 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-08 11:02:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.82 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-08 11:00:58 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-08 11:14:28 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-08 11:04:02 | Pitabeddara (Nilwala Ganga) | 1.61 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 11:03:32 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 11:03:15 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 11:02:43 | Thaldena (Mahaweli Ganga) | 1.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 11:02:07 | Nakkala (Kumbukkan Oya) | 1.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 11:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:03:28 | Ellagawa (Kalu Ganga) | 5.36 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:01 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:28 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:37 | Holombuwa (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:01:22 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 11:20:58 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | -0.008 |  |
| 2026-12-08 11:01:52 | Siyambalanduwa (Heda Oya) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:03:28 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:05:04 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:06:50 | Magura (Kalu Ganga) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-08 11:13:38 | Baddegama (Gin Ganga) | 2.05 | 🟢 Normal | -0.017 |  |
| 2026-12-08 11:08:52 | Giriulla (Maha Oya) | 2.85 | 🟢 Normal | -0.018 |  |
| 2026-12-08 11:01:57 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.031 |  |
| 2026-12-08 11:06:00 | Glencourse (Kelani Ganga) | 10.65 | 🟢 Normal | -0.051 |  |
| 2026-12-08 11:03:46 | Hanwella (Kelani Ganga) | 2.71 | 🟢 Normal | -0.061 |  |
| 2026-12-08 11:03:05 | Weraganthota (Mahaweli Ganga) | 0.34 | 🟢 Normal | -0.077 |  |
| 2026-12-08 11:05:39 | Badalgama (Maha Oya) | 3.89 | 🟢 Normal | -0.078 |  |
| 2026-12-08 11:03:48 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | -0.092 |  |
| 2026-12-08 11:06:21 | Padiyathalawa (Maduru Oya) | 2.43 | 🟢 Normal | -0.448 |  |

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

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)