# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_03:30:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,318 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 03:30:25 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.033 |  |
| 2026-12-20 03:14:27 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -0.005 |  |
| 2026-12-20 03:14:22 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.027 |  |
| 2026-12-20 03:09:43 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-20 03:09:00 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:08:50 | Hanwella (Kelani Ganga) | 1.32 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-20 03:07:39 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:07:02 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:06:42 | Panadugama (Nilwala Ganga) | 3.83 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 03:06:17 | Katharagama (Menik Ganga) | 0.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 03:06:17 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | -0.010 |  |
| 2026-12-20 03:05:58 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:05:49 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:05:38 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.018 |  |
| 2026-12-20 03:05:01 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-20 03:04:55 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:04:54 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 03:04:01 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | 0.180 | 🔺 Rising |
| 2026-12-20 03:03:28 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:03:23 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:56 | Thawalama (Gin Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:55 | Ellagawa (Kalu Ganga) | 4.75 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:52 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-20 03:02:48 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:38 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:34 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 03:02:29 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:16 | Glencourse (Kelani Ganga) | 9.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-20 03:02:11 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:01:43 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:01:17 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:01:02 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:00:39 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 03:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | 0.180 | 🔺 Rising |
| 2026-12-20 03:08:50 | Hanwella (Kelani Ganga) | 1.32 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-20 03:05:01 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-20 03:02:16 | Glencourse (Kelani Ganga) | 9.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-20 03:02:52 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-20 03:02:34 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 03:04:54 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 01:01:40 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 03:06:17 | Katharagama (Menik Ganga) | 0.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 03:06:42 | Panadugama (Nilwala Ganga) | 3.83 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 03:07:02 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:09:00 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:01:17 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:01:02 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:11 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:01:43 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:04:01 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-19 18:02:26 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:00:39 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:04:55 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:03:23 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:55 | Ellagawa (Kalu Ganga) | 4.75 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:05:58 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:59:24 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:03:28 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:29 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:07:39 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:02:56 | Thawalama (Gin Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:06:17 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:05:49 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:14:27 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -0.005 |  |
| 2026-12-20 03:06:17 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | -0.010 |  |
| 2026-12-20 03:09:43 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-19 18:01:47 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-12-20 03:05:38 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.018 |  |
| 2026-12-20 03:14:22 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.027 |  |
| 2026-12-20 03:30:25 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.033 |  |
| 2026-12-20 02:07:16 | Putupaula (Kalu Ganga) | 0.42 | 🟢 Normal | -0.039 |  |
| 2026-12-19 18:00:09 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | -0.073 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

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

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)