# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_19:12:19-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,911 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 19:12:19 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:09:43 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.018 |  |
| 2026-12-01 19:08:27 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-01 19:07:41 | Baddegama (Gin Ganga) | 1.56 | 🟢 Normal | -0.027 |  |
| 2026-12-01 19:07:29 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:07:01 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | -0.009 |  |
| 2026-12-01 19:06:46 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:06:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | -0.038 |  |
| 2026-12-01 19:05:57 | Hanwella (Kelani Ganga) | 1.59 | 🟢 Normal | -0.029 |  |
| 2026-12-01 19:05:37 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:05:23 | Thalgahagoda (Nilwala Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:05:21 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.009 |  |
| 2026-12-01 19:04:53 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:04:36 | Moraketiya (Walawe Ganga) | 1.13 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-01 19:04:26 | Moragaswewa (Deduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:03:52 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-01 19:03:44 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:03:35 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:03:34 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:03:23 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.019 |  |
| 2026-12-01 19:03:14 | Glencourse (Kelani Ganga) | 9.60 | 🟢 Normal | -0.031 |  |
| 2026-12-01 19:03:10 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:03:05 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:03:05 | Thawalama (Gin Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-01 19:03:04 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:03:00 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.178 | 🔺 Rising |
| 2026-12-01 19:02:52 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.040 |  |
| 2026-12-01 19:02:43 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:02:42 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:02:37 | Thaldena (Mahaweli Ganga) | 0.44 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-01 19:02:21 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-01 19:01:52 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:01:51 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:01:48 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:01:36 | Panadugama (Nilwala Ganga) | 4.41 | 🟢 Normal | -0.056 |  |
| 2026-12-01 19:00:12 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:45:19 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-01 18:45:18 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.035 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 19:03:00 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.178 | 🔺 Rising |
| 2026-12-01 19:02:37 | Thaldena (Mahaweli Ganga) | 0.44 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-01 19:04:36 | Moraketiya (Walawe Ganga) | 1.13 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-01 19:03:52 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-01 19:08:27 | Putupaula (Kalu Ganga) | 0.82 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-01 19:02:21 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-01 18:03:05 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:03:35 | Nakkala (Kumbukkan Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:04:26 | Moragaswewa (Deduru Oya) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:12:19 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:01:48 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:02:18 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:00:12 | Magura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:07:29 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:01:51 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:03:44 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:02:43 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:03:34 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:05:37 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:04:53 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 18:00:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:01:52 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-01 19:07:01 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | -0.009 |  |
| 2026-12-01 19:05:21 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.009 |  |
| 2026-12-01 19:02:42 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:05:23 | Thalgahagoda (Nilwala Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:06:46 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:03:10 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:03:05 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:03:04 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-01 19:09:43 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.018 |  |
| 2026-12-01 19:03:23 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.019 |  |
| 2026-12-01 19:03:05 | Thawalama (Gin Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-01 19:07:41 | Baddegama (Gin Ganga) | 1.56 | 🟢 Normal | -0.027 |  |
| 2026-12-01 19:05:57 | Hanwella (Kelani Ganga) | 1.59 | 🟢 Normal | -0.029 |  |
| 2026-12-01 19:03:14 | Glencourse (Kelani Ganga) | 9.60 | 🟢 Normal | -0.031 |  |
| 2026-12-01 19:06:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.30 | 🟢 Normal | -0.038 |  |
| 2026-12-01 19:02:52 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.040 |  |
| 2026-12-01 19:01:36 | Panadugama (Nilwala Ganga) | 4.41 | 🟢 Normal | -0.056 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)