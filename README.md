# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_20:16:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,757 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 20:16:54 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:14:06 | Thalgahagoda (Nilwala Ganga) | 0.47 | 🟢 Normal | -0.036 |  |
| 2026-12-22 20:12:44 | Nakkala (Kumbukkan Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:12:29 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-22 20:10:26 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-22 20:08:17 | Dunamale (Aththanagalu Oya) | 1.03 | 🟢 Normal | -0.009 |  |
| 2026-12-22 20:07:27 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:07:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.70 | 🟢 Normal | -0.026 |  |
| 2026-12-22 20:06:45 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:06:41 | Putupaula (Kalu Ganga) | 0.23 | 🟢 Normal | -0.031 |  |
| 2026-12-22 20:06:19 | Baddegama (Gin Ganga) | 1.03 | 🟢 Normal | -0.025 |  |
| 2026-12-22 20:05:58 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.134 |  |
| 2026-12-22 20:05:29 | Glencourse (Kelani Ganga) | 9.26 | 🟢 Normal | -0.039 |  |
| 2026-12-22 20:05:28 | Pitabeddara (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:05:02 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-22 20:04:51 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:04:48 | Hanwella (Kelani Ganga) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-22 20:03:52 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:03:41 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:03:40 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 20:03:30 | Ellagawa (Kalu Ganga) | 4.52 | 🟢 Normal | -0.018 |  |
| 2026-12-22 20:03:18 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:03:08 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:02:48 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:02:23 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:02:20 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-22 20:02:03 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:01:46 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:01:11 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-22 20:01:10 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:01:02 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:00:44 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:00:44 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:00:36 | Nakkala (Kumbukkan Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:00:27 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | 0.235 | 🔺 Rising |
| 2026-12-22 19:57:42 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 20:00:27 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | 0.235 | 🔺 Rising |
| 2026-12-22 20:10:26 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-22 20:12:29 | Peradeniya (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-22 20:05:02 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-22 20:01:11 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-22 20:02:20 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-22 20:03:40 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 20:12:44 | Nakkala (Kumbukkan Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:01:10 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:00:44 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:01:46 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:06:45 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:05:28 | Pitabeddara (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:03:52 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:01:02 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:00:44 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:02:03 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:07:27 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:03:08 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:02:48 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:04:51 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:02:23 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:03:18 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:16:54 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:03:14 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:03:41 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-22 20:08:17 | Dunamale (Aththanagalu Oya) | 1.03 | 🟢 Normal | -0.009 |  |
| 2026-12-22 20:04:48 | Hanwella (Kelani Ganga) | 1.05 | 🟢 Normal | -0.010 |  |
| 2026-12-22 20:03:30 | Ellagawa (Kalu Ganga) | 4.52 | 🟢 Normal | -0.018 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-22 20:06:19 | Baddegama (Gin Ganga) | 1.03 | 🟢 Normal | -0.025 |  |
| 2026-12-22 20:07:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.70 | 🟢 Normal | -0.026 |  |
| 2026-12-22 20:06:41 | Putupaula (Kalu Ganga) | 0.23 | 🟢 Normal | -0.031 |  |
| 2026-12-22 20:14:06 | Thalgahagoda (Nilwala Ganga) | 0.47 | 🟢 Normal | -0.036 |  |
| 2026-12-22 20:05:29 | Glencourse (Kelani Ganga) | 9.26 | 🟢 Normal | -0.039 |  |
| 2026-12-22 19:03:04 | Magura (Kalu Ganga) | 1.10 | 🟢 Normal | -0.042 |  |
| 2026-12-22 20:05:58 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.134 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)