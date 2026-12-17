# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_02:32:21-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,491 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 02:32:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:28:09 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:25:48 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-18 02:20:23 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:18:34 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:18:33 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:06:11 | Badalgama (Maha Oya) | 2.74 | 🟢 Normal | -0.005 |  |
| 2026-12-18 02:04:49 | Manampitiya (Mahaweli Ganga) | 2.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 02:04:46 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | -0.047 |  |
| 2026-12-18 02:04:42 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:04:26 | Rathnapura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.014 |  |
| 2026-12-18 02:04:00 | Giriulla (Maha Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:03:55 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:03:54 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 02:03:48 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-18 02:03:47 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:03:22 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.015 |  |
| 2026-12-18 02:03:11 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | -1.241 |  |
| 2026-12-18 02:02:57 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 02:02:44 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.039 |  |
| 2026-12-18 02:02:42 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -1.241 |  |
| 2026-12-18 02:02:19 | Thanamalwila (Kirindi Oya) | 1.07 | 🟢 Normal | -0.012 |  |
| 2026-12-18 02:02:14 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.040 |  |
| 2026-12-18 02:02:13 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:02:10 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:01:36 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:01:01 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.010 |  |
| 2026-12-18 02:00:49 | Moraketiya (Walawe Ganga) | 1.35 | 🟢 Normal | -0.030 |  |
| 2026-12-18 02:00:44 | Magura (Kalu Ganga) | 1.43 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 01:07:15 | Holombuwa (Kelani Ganga) | 0.64 | 🟢 Normal | 3.130 | 🔺 Rising |
| 2026-12-17 18:02:48 | Weraganthota (Mahaweli Ganga) | 0.14 | 🟢 Normal | 1.382 | 🔺 Rising |
| 2026-12-18 02:04:49 | Manampitiya (Mahaweli Ganga) | 2.25 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 02:03:54 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 02:02:57 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 02:25:48 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-18 02:04:42 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:01:36 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:28:09 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:04:00 | Giriulla (Maha Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:00:44 | Magura (Kalu Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:04:55 | Padiyathalawa (Maduru Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:03:47 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:02:10 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:18:34 | Dunamale (Aththanagalu Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:20:23 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-18 01:35:42 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:30 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:03:55 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-18 00:03:49 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-18 01:35:54 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:32:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-18 02:06:11 | Badalgama (Maha Oya) | 2.74 | 🟢 Normal | -0.005 |  |
| 2026-12-18 01:39:53 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.007 |  |
| 2026-12-18 01:08:42 | Panadugama (Nilwala Ganga) | 3.20 | 🟢 Normal | -0.010 |  |
| 2026-12-18 02:01:01 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | -0.010 |  |
| 2026-12-18 02:03:48 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-18 01:49:46 | Thalgahagoda (Nilwala Ganga) | 0.56 | 🟢 Normal | -0.011 |  |
| 2026-12-18 02:02:19 | Thanamalwila (Kirindi Oya) | 1.07 | 🟢 Normal | -0.012 |  |
| 2026-12-18 02:04:26 | Rathnapura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.014 |  |
| 2026-12-18 02:03:22 | Hanwella (Kelani Ganga) | 1.62 | 🟢 Normal | -0.015 |  |
| 2026-12-17 18:02:45 | Galgamuwa (Mee Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-18 01:05:23 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-18 00:05:25 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | -0.030 |  |
| 2026-12-18 02:00:49 | Moraketiya (Walawe Ganga) | 1.35 | 🟢 Normal | -0.030 |  |
| 2026-12-18 02:02:44 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.039 |  |
| 2026-12-18 02:02:14 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.040 |  |
| 2026-12-18 02:04:46 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | -0.047 |  |
| 2026-12-18 02:03:11 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | -1.241 |  |

## River Water Level Charts by Station

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)