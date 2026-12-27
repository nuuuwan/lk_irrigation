# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_03:29:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,487 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 03:29:00 | Panadugama (Nilwala Ganga) | 3.08 | 🟢 Normal | -1.500 |  |
| 2026-12-28 03:28:36 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | -1.500 |  |
| 2026-12-28 03:22:18 | Ellagawa (Kalu Ganga) | 6.10 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-28 03:19:20 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-28 03:14:45 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.563 | 🔺 Rising |
| 2026-12-28 03:14:39 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:13:41 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.563 | 🔺 Rising |
| 2026-12-28 03:11:21 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:11:20 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:10:55 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:10:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:10:41 | Baddegama (Gin Ganga) | 1.75 | 🟢 Normal | 0.158 | 🔺 Rising |
| 2026-12-28 03:08:13 | Hanwella (Kelani Ganga) | 0.64 | 🟢 Normal | -0.011 |  |
| 2026-12-28 03:07:05 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:07:04 | Dunamale (Aththanagalu Oya) | 1.03 | 🟢 Normal | -0.020 |  |
| 2026-12-28 03:07:03 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:06:53 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:06:24 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:05:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.64 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-28 03:05:03 | Kithulgala (Kelani Ganga) | 1.64 | 🟢 Normal | -0.033 |  |
| 2026-12-28 03:05:02 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | -0.024 |  |
| 2026-12-28 03:04:53 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:04:45 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:04:44 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:04:44 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:04:43 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:04:34 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.048 |  |
| 2026-12-28 03:03:36 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:03:30 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-28 03:03:27 | Glencourse (Kelani Ganga) | 9.62 | 🟢 Normal | 0.608 | 🔺 Rising |
| 2026-12-28 03:03:01 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | -0.005 |  |
| 2026-12-28 03:02:51 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:02:48 | Magura (Kalu Ganga) | 3.60 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-28 03:02:38 | Thawalama (Gin Ganga) | 2.06 | 🟢 Normal | -0.156 |  |
| 2026-12-28 03:02:06 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | -0.011 |  |
| 2026-12-28 03:01:38 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:01:28 | Rathnapura (Kalu Ganga) | 2.94 | 🟢 Normal | -0.169 |  |
| 2026-12-28 03:01:09 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:01:01 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:00:54 | Nakkala (Kumbukkan Oya) | 1.32 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 03:03:27 | Glencourse (Kelani Ganga) | 9.62 | 🟢 Normal | 0.608 | 🔺 Rising |
| 2026-12-28 03:14:45 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.563 | 🔺 Rising |
| 2026-12-28 03:05:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.64 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-28 03:10:41 | Baddegama (Gin Ganga) | 1.75 | 🟢 Normal | 0.158 | 🔺 Rising |
| 2026-12-28 03:02:48 | Magura (Kalu Ganga) | 3.60 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-28 03:22:18 | Ellagawa (Kalu Ganga) | 6.10 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-28 03:19:20 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-28 03:03:30 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 18:02:35 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:11:21 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:00:54 | Nakkala (Kumbukkan Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:01:01 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:03:36 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:04:44 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 23:21:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:01:09 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:10:50 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:01:38 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:04:53 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:04:45 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:06:53 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 02:03:07 | Badalgama (Maha Oya) | 2.32 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:10:55 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:14:39 | Urawa (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:06:24 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:07:05 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-28 03:03:01 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | -0.005 |  |
| 2026-12-28 03:08:13 | Hanwella (Kelani Ganga) | 0.64 | 🟢 Normal | -0.011 |  |
| 2026-12-28 03:02:06 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | -0.011 |  |
| 2026-12-28 03:07:04 | Dunamale (Aththanagalu Oya) | 1.03 | 🟢 Normal | -0.020 |  |
| 2026-12-28 02:03:00 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.023 |  |
| 2026-12-28 03:05:02 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | -0.024 |  |
| 2026-12-28 03:05:03 | Kithulgala (Kelani Ganga) | 1.64 | 🟢 Normal | -0.033 |  |
| 2026-12-28 03:04:34 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.048 |  |
| 2026-12-28 03:02:38 | Thawalama (Gin Ganga) | 2.06 | 🟢 Normal | -0.156 |  |
| 2026-12-28 03:01:28 | Rathnapura (Kalu Ganga) | 2.94 | 🟢 Normal | -0.169 |  |
| 2026-12-28 03:29:00 | Panadugama (Nilwala Ganga) | 3.08 | 🟢 Normal | -1.500 |  |

## River Water Level Charts by Station

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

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

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)