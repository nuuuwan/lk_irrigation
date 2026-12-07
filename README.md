# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_19:19:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,297 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 19:19:51 | Panadugama (Nilwala Ganga) | 5.70 | 🟡 Alert | -0.019 |  |
| 2026-12-07 19:17:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.15 | 🟢 Normal | -0.032 |  |
| 2026-12-07 19:14:14 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | -0.058 |  |
| 2026-12-07 19:11:48 | Horowpothana (Yan Oya) | 6.36 | 🟡 Alert | 0.073 | 🔺 Rising |
| 2026-12-07 19:11:31 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | -0.018 |  |
| 2026-12-07 19:11:22 | Pitabeddara (Nilwala Ganga) | 1.74 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 19:08:50 | Padiyathalawa (Maduru Oya) | 1.95 | 🟢 Normal | -0.037 |  |
| 2026-12-07 19:08:24 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.155 | 🔺 Rising |
| 2026-12-07 19:08:09 | Baddegama (Gin Ganga) | 2.51 | 🟢 Normal | -0.072 |  |
| 2026-12-07 19:07:37 | Ellagawa (Kalu Ganga) | 5.67 | 🟢 Normal | -0.046 |  |
| 2026-12-07 19:07:22 | Thaldena (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.037 |  |
| 2026-12-07 19:07:09 | Badalgama (Maha Oya) | 4.12 | 🟢 Normal | 0.260 | 🔺 Rising |
| 2026-12-07 19:07:06 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 19:06:59 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 19:06:53 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.028 |  |
| 2026-12-07 19:06:53 | Rathnapura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.018 |  |
| 2026-12-07 19:06:08 | Nakkala (Kumbukkan Oya) | 3.16 | 🟢 Normal | 0.936 | 🔺 Rising |
| 2026-12-07 19:05:13 | Deraniyagala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.962 | 🔺 Rising |
| 2026-12-07 19:05:01 | Holombuwa (Kelani Ganga) | 2.21 | 🟢 Normal | -0.300 |  |
| 2026-12-07 19:04:55 | Magura (Kalu Ganga) | 1.93 | 🟢 Normal | -0.010 |  |
| 2026-12-07 19:04:45 | Glencourse (Kelani Ganga) | 11.48 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-07 19:04:33 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-07 19:04:32 | Manampitiya (Mahaweli Ganga) | 5.23 | 🟠 Minor Flood | 0.032 | 🔺 Rising |
| 2026-12-07 19:03:57 | Peradeniya (Mahaweli Ganga) | 4.10 | 🟢 Normal | -0.058 |  |
| 2026-12-07 19:03:37 | Giriulla (Maha Oya) | 4.38 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-07 19:03:05 | Moraketiya (Walawe Ganga) | 2.72 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-07 19:02:54 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-07 19:02:41 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 19:02:39 | Kithulgala (Kelani Ganga) | 2.11 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-07 19:02:35 | Siyambalanduwa (Heda Oya) | 2.64 | 🟢 Normal | 0.358 | 🔺 Rising |
| 2026-12-07 19:02:34 | Hanwella (Kelani Ganga) | 2.70 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-07 19:02:29 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-07 19:02:24 | Yaka Wewa (Ma Oya) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-07 19:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-07 19:01:46 | Dunamale (Aththanagalu Oya) | 2.24 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-07 19:01:37 | Moragaswewa (Deduru Oya) | 3.80 | 🟢 Normal | 0.021 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 19:04:32 | Manampitiya (Mahaweli Ganga) | 5.23 | 🟠 Minor Flood | 0.032 | 🔺 Rising |
| 2026-12-07 19:07:06 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 19:11:48 | Horowpothana (Yan Oya) | 6.36 | 🟡 Alert | 0.073 | 🔺 Rising |
| 2026-12-07 19:19:51 | Panadugama (Nilwala Ganga) | 5.70 | 🟡 Alert | -0.019 |  |
| 2026-12-07 19:05:13 | Deraniyagala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.962 | 🔺 Rising |
| 2026-12-07 19:06:08 | Nakkala (Kumbukkan Oya) | 3.16 | 🟢 Normal | 0.936 | 🔺 Rising |
| 2026-12-07 19:02:35 | Siyambalanduwa (Heda Oya) | 2.64 | 🟢 Normal | 0.358 | 🔺 Rising |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 19:07:09 | Badalgama (Maha Oya) | 4.12 | 🟢 Normal | 0.260 | 🔺 Rising |
| 2026-12-07 19:01:46 | Dunamale (Aththanagalu Oya) | 2.24 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-07 19:08:24 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.155 | 🔺 Rising |
| 2026-12-07 19:03:37 | Giriulla (Maha Oya) | 4.38 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-07 19:02:34 | Hanwella (Kelani Ganga) | 2.70 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-07 19:11:22 | Pitabeddara (Nilwala Ganga) | 1.74 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 19:02:39 | Kithulgala (Kelani Ganga) | 2.11 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-07 19:04:45 | Glencourse (Kelani Ganga) | 11.48 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-07 19:01:37 | Moragaswewa (Deduru Oya) | 3.80 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-07 19:03:05 | Moraketiya (Walawe Ganga) | 2.72 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-07 19:06:59 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 19:02:41 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 19:02:54 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-07 19:04:33 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-07 19:04:55 | Magura (Kalu Ganga) | 1.93 | 🟢 Normal | -0.010 |  |
| 2026-12-07 19:01:58 | Nawalapitiya (Mahaweli Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-07 19:02:24 | Yaka Wewa (Ma Oya) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-07 19:11:31 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | -0.018 |  |
| 2026-12-07 19:06:53 | Rathnapura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.018 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-07 19:02:29 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-07 19:06:53 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.028 |  |
| 2026-12-07 19:17:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.15 | 🟢 Normal | -0.032 |  |
| 2026-12-07 19:07:22 | Thaldena (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.037 |  |
| 2026-12-07 19:08:50 | Padiyathalawa (Maduru Oya) | 1.95 | 🟢 Normal | -0.037 |  |
| 2026-12-07 19:07:37 | Ellagawa (Kalu Ganga) | 5.67 | 🟢 Normal | -0.046 |  |
| 2026-12-07 19:03:57 | Peradeniya (Mahaweli Ganga) | 4.10 | 🟢 Normal | -0.058 |  |
| 2026-12-07 19:14:14 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | -0.058 |  |
| 2026-12-07 19:08:09 | Baddegama (Gin Ganga) | 2.51 | 🟢 Normal | -0.072 |  |
| 2026-12-07 19:05:01 | Holombuwa (Kelani Ganga) | 2.21 | 🟢 Normal | -0.300 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)