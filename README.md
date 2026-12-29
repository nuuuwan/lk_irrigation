# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_13:17:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,759 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 13:17:09 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | -0.025 |  |
| 2026-12-29 13:13:33 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:12:27 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-29 13:11:12 | Peradeniya (Mahaweli Ganga) | 1.86 | 🟢 Normal | -0.064 |  |
| 2026-12-29 13:10:46 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.020 |  |
| 2026-12-29 13:09:38 | Galgamuwa (Mee Oya) | 0.77 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-29 13:08:30 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | -0.038 |  |
| 2026-12-29 13:08:19 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:07:37 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:07:31 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-29 13:05:43 | Glencourse (Kelani Ganga) | 9.16 | 🟢 Normal | -0.049 |  |
| 2026-12-29 13:05:34 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:05:28 | Holombuwa (Kelani Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:05:12 | Moragaswewa (Deduru Oya) | 0.53 | 🟢 Normal | -0.023 |  |
| 2026-12-29 13:04:49 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:04:27 | Kuda Oya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:04:18 | Manampitiya (Mahaweli Ganga) | 2.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 13:04:09 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | -0.020 |  |
| 2026-12-29 13:04:06 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:03:47 | Panadugama (Nilwala Ganga) | 3.12 | 🟢 Normal | -0.030 |  |
| 2026-12-29 13:03:18 | Hanwella (Kelani Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:03:16 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:03:10 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:03:06 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | -0.030 |  |
| 2026-12-29 13:03:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.82 | 🟢 Normal | -0.090 |  |
| 2026-12-29 13:02:49 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:02:48 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:02:29 | Rathnapura (Kalu Ganga) | 1.46 | 🟢 Normal | -0.031 |  |
| 2026-12-29 13:02:26 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:02:24 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | -0.020 |  |
| 2026-12-29 13:02:19 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.110 |  |
| 2026-12-29 13:02:11 | Pitabeddara (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-29 13:02:08 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:01:55 | Weraganthota (Mahaweli Ganga) | -1.14 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-29 13:01:32 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:01:08 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:01:06 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-29 13:00:52 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 13:00:37 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 13:01:55 | Weraganthota (Mahaweli Ganga) | -1.14 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-29 13:02:11 | Pitabeddara (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-29 13:07:31 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-29 13:09:38 | Galgamuwa (Mee Oya) | 0.77 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-29 13:12:27 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-29 13:00:52 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 13:04:18 | Manampitiya (Mahaweli Ganga) | 2.22 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 13:01:32 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:04:49 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:08:19 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:00:37 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:03:10 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:02:49 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:04:06 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:05:28 | Holombuwa (Kelani Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:13:33 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:04:27 | Kuda Oya (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:01:08 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 13:05:34 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:07:37 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:03:18 | Hanwella (Kelani Ganga) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:02:08 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:02:48 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:03:16 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:02:26 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-29 13:04:09 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | -0.020 |  |
| 2026-12-29 13:02:24 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | -0.020 |  |
| 2026-12-29 13:10:46 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.020 |  |
| 2026-12-29 13:01:06 | Nakkala (Kumbukkan Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-29 13:05:12 | Moragaswewa (Deduru Oya) | 0.53 | 🟢 Normal | -0.023 |  |
| 2026-12-29 13:17:09 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | -0.025 |  |
| 2026-12-29 13:03:06 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | -0.030 |  |
| 2026-12-29 13:03:47 | Panadugama (Nilwala Ganga) | 3.12 | 🟢 Normal | -0.030 |  |
| 2026-12-29 13:02:29 | Rathnapura (Kalu Ganga) | 1.46 | 🟢 Normal | -0.031 |  |
| 2026-12-29 13:08:30 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | -0.038 |  |
| 2026-12-29 13:05:43 | Glencourse (Kelani Ganga) | 9.16 | 🟢 Normal | -0.049 |  |
| 2026-12-29 13:11:12 | Peradeniya (Mahaweli Ganga) | 1.86 | 🟢 Normal | -0.064 |  |
| 2026-12-29 13:03:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.82 | 🟢 Normal | -0.090 |  |
| 2026-12-29 13:02:19 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.110 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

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

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)