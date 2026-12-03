# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_00:16:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,876 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Magura — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert; 🟡 Thawalama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 00:16:30 | Magura (Kalu Ganga) | 4.87 | 🟡 Alert | 432.000 | 🔺 Rising |
| 2026-12-04 00:16:29 | Magura (Kalu Ganga) | 4.75 | 🟡 Alert | 432.000 | 🔺 Rising |
| 2026-12-04 00:14:17 | Putupaula (Kalu Ganga) | 1.66 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-04 00:11:14 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.021 |  |
| 2026-12-04 00:10:42 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:10:40 | Badalgama (Maha Oya) | 3.27 | 🟢 Normal | -0.017 |  |
| 2026-12-04 00:10:23 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:10:10 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.027 |  |
| 2026-12-04 00:08:02 | Moraketiya (Walawe Ganga) | 1.50 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-04 00:07:48 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | -0.020 |  |
| 2026-12-04 00:05:25 | Hanwella (Kelani Ganga) | 3.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 00:05:21 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.050 |  |
| 2026-12-04 00:05:02 | Manampitiya (Mahaweli Ganga) | 2.45 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-04 00:04:58 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | -0.030 |  |
| 2026-12-04 00:04:34 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-12-04 00:04:27 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:04:19 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:03:54 | Giriulla (Maha Oya) | 2.28 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-04 00:03:47 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:03:40 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.020 |  |
| 2026-12-04 00:03:37 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 00:03:24 | Pitabeddara (Nilwala Ganga) | 1.85 | 🟢 Normal | -0.146 |  |
| 2026-12-04 00:03:05 | Yaka Wewa (Ma Oya) | 1.08 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-04 00:02:50 | Panadugama (Nilwala Ganga) | 5.35 | 🟡 Alert | -0.214 |  |
| 2026-12-04 00:02:46 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:02:39 | Nakkala (Kumbukkan Oya) | 2.41 | 🟢 Normal | -0.304 |  |
| 2026-12-04 00:02:36 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | -0.050 |  |
| 2026-12-04 00:02:36 | Siyambalanduwa (Heda Oya) | 1.67 | 🟢 Normal | -0.030 |  |
| 2026-12-04 00:02:34 | Thawalama (Gin Ganga) | 4.25 | 🟡 Alert | -0.518 |  |
| 2026-12-04 00:02:32 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.102 |  |
| 2026-12-04 00:01:56 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:01:41 | Ellagawa (Kalu Ganga) | 5.68 | 🟢 Normal | -0.051 |  |
| 2026-12-04 00:01:31 | Moragaswewa (Deduru Oya) | 1.37 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-04 00:01:13 | Baddegama (Gin Ganga) | 2.71 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-04 00:01:05 | Peradeniya (Mahaweli Ganga) | 2.73 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 00:16:30 | Magura (Kalu Ganga) | 4.87 | 🟡 Alert | 432.000 | 🔺 Rising |
| 2026-12-04 00:04:34 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-12-04 00:02:50 | Panadugama (Nilwala Ganga) | 5.35 | 🟡 Alert | -0.214 |  |
| 2026-12-04 00:02:34 | Thawalama (Gin Ganga) | 4.25 | 🟡 Alert | -0.518 |  |
| 2026-12-04 00:14:17 | Putupaula (Kalu Ganga) | 1.66 | 🟢 Normal | 0.192 | 🔺 Rising |
| 2026-12-04 00:01:31 | Moragaswewa (Deduru Oya) | 1.37 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-04 00:03:54 | Giriulla (Maha Oya) | 2.28 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-04 00:01:13 | Baddegama (Gin Ganga) | 2.71 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-04 00:05:02 | Manampitiya (Mahaweli Ganga) | 2.45 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-04 00:08:02 | Moraketiya (Walawe Ganga) | 1.50 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-04 00:03:05 | Yaka Wewa (Ma Oya) | 1.08 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 23:05:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.98 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 00:05:25 | Hanwella (Kelani Ganga) | 3.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 00:03:37 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 00:03:47 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:10:23 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:02:46 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:10:42 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:04:27 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:01:56 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:04:19 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-04 00:01:05 | Peradeniya (Mahaweli Ganga) | 2.73 | 🟢 Normal | -0.010 |  |
| 2026-12-04 00:10:40 | Badalgama (Maha Oya) | 3.27 | 🟢 Normal | -0.017 |  |
| 2026-12-04 00:03:40 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.020 |  |
| 2026-12-04 00:07:48 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | -0.020 |  |
| 2026-12-04 00:11:14 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.021 |  |
| 2026-12-04 00:10:10 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.027 |  |
| 2026-12-04 00:04:58 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | -0.030 |  |
| 2026-12-04 00:02:36 | Siyambalanduwa (Heda Oya) | 1.67 | 🟢 Normal | -0.030 |  |
| 2026-12-04 00:05:21 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.050 |  |
| 2026-12-04 00:02:36 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | -0.050 |  |
| 2026-12-04 00:01:41 | Ellagawa (Kalu Ganga) | 5.68 | 🟢 Normal | -0.051 |  |
| 2026-12-03 21:03:04 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | -0.063 |  |
| 2026-12-04 00:02:32 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | -0.102 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-04 00:03:24 | Pitabeddara (Nilwala Ganga) | 1.85 | 🟢 Normal | -0.146 |  |
| 2026-12-04 00:02:39 | Nakkala (Kumbukkan Oya) | 2.41 | 🟢 Normal | -0.304 |  |

## River Water Level Charts by Station

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)