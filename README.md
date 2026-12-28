# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_03:20:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,375 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 03:20:43 | Thawalama (Gin Ganga) | 1.67 | 🟢 Normal | -0.025 |  |
| 2026-12-29 03:15:18 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:13:40 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:13:05 | Magura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.014 |  |
| 2026-12-29 03:12:41 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:11:09 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 03:10:25 | Rathnapura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-29 03:09:18 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-29 03:08:48 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-29 03:07:01 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:06:42 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | -0.020 |  |
| 2026-12-29 03:05:28 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:04:45 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | -0.096 |  |
| 2026-12-29 03:04:41 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:04:40 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:04:40 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | -0.009 |  |
| 2026-12-29 03:04:39 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:04:27 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-29 03:03:47 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-29 03:03:45 | Urawa (Nilwala Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:03:24 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:03:03 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-29 03:02:59 | Padiyathalawa (Maduru Oya) | 1.28 | 🟢 Normal | 0.005 |  |
| 2026-12-29 03:02:59 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:02:49 | Manampitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.726 |  |
| 2026-12-29 03:02:43 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:02:21 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:01:54 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.021 |  |
| 2026-12-29 03:01:26 | Moragaswewa (Deduru Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:01:23 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-29 03:01:14 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | -0.030 |  |
| 2026-12-29 03:01:12 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.190 | 🔺 Rising |
| 2026-12-29 03:01:08 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:00:58 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:00:20 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 03:01:12 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.190 | 🔺 Rising |
| 2026-12-28 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.23 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-29 03:08:48 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-29 03:09:18 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-29 03:10:25 | Rathnapura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-29 02:12:24 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-29 03:03:03 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-29 03:03:47 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-29 02:06:45 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 03:11:09 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-29 03:02:59 | Padiyathalawa (Maduru Oya) | 1.28 | 🟢 Normal | 0.005 |  |
| 2026-12-29 03:13:40 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:01:26 | Moragaswewa (Deduru Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:12:41 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:03:24 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:07:01 | Pitabeddara (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:02:59 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:15:18 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:02:43 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:02:21 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:01:08 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:04:41 | Katharagama (Menik Ganga) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:05:28 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 17:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:03:45 | Urawa (Nilwala Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-29 02:06:29 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 03:04:40 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | -0.009 |  |
| 2026-12-29 03:01:23 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-28 18:05:56 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.010 |  |
| 2026-12-29 03:00:20 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | -0.011 |  |
| 2026-12-29 03:13:05 | Magura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.014 |  |
| 2026-12-29 03:04:27 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-29 03:06:42 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | -0.020 |  |
| 2026-12-29 03:01:54 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.021 |  |
| 2026-12-29 03:20:43 | Thawalama (Gin Ganga) | 1.67 | 🟢 Normal | -0.025 |  |
| 2026-12-29 03:01:14 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | -0.030 |  |
| 2026-12-29 02:02:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | -0.044 |  |
| 2026-12-29 03:04:45 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | -0.096 |  |
| 2026-12-29 03:02:49 | Manampitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.726 |  |

## River Water Level Charts by Station

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)