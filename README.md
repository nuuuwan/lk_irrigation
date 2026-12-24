# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_17:15:04-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,451 measurements** from **39** stations.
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
| 2026-12-24 17:15:04 | Rathnapura (Kalu Ganga) | 1.08 | 🟢 Normal | -0.008 |  |
| 2026-12-24 17:15:03 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:14:46 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:11:22 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.089 |  |
| 2026-12-24 17:11:04 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:10:49 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:10:32 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.009 |  |
| 2026-12-24 17:10:30 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | -0.018 |  |
| 2026-12-24 17:10:19 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.203 |  |
| 2026-12-24 17:09:27 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:08:31 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:07:44 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | -0.147 |  |
| 2026-12-24 17:06:18 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:05:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.69 | 🟢 Normal | -0.134 |  |
| 2026-12-24 17:04:52 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.031 |  |
| 2026-12-24 17:04:31 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:04:16 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.306 | 🔺 Rising |
| 2026-12-24 17:03:57 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:03:49 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:03:45 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:03:22 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | -0.010 |  |
| 2026-12-24 17:03:15 | Panadugama (Nilwala Ganga) | 3.49 | 🟢 Normal | -0.011 |  |
| 2026-12-24 17:03:03 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:55 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.148 |  |
| 2026-12-24 17:02:49 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:02:46 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:42 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:42 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:39 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | -0.071 |  |
| 2026-12-24 17:02:37 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:02:26 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 17:02:21 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 17:02:08 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 17:02:05 | Siyambalanduwa (Heda Oya) | 0.80 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:01:43 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:01:10 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:00:38 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-24 17:00:11 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | -0.071 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 17:04:16 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.306 | 🔺 Rising |
| 2026-12-24 17:02:26 | Magura (Kalu Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 17:02:21 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 17:00:38 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.014 | 🔺 Rising |
| 2026-12-24 17:02:08 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-24 17:01:10 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:04:31 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 17:02:46 | Moragaswewa (Deduru Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:15:03 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:42 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:03:03 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:03:45 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:02:42 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:11:04 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:09:27 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:03:49 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:06:18 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:01:43 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:08:31 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:14:46 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:10:49 | Thalgahagoda (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:03:57 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-24 17:15:04 | Rathnapura (Kalu Ganga) | 1.08 | 🟢 Normal | -0.008 |  |
| 2026-12-24 17:10:32 | Thawalama (Gin Ganga) | 1.64 | 🟢 Normal | -0.009 |  |
| 2026-12-24 17:03:22 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | -0.010 |  |
| 2026-12-24 17:03:15 | Panadugama (Nilwala Ganga) | 3.49 | 🟢 Normal | -0.011 |  |
| 2026-12-24 17:10:30 | Weraganthota (Mahaweli Ganga) | -1.28 | 🟢 Normal | -0.018 |  |
| 2026-12-24 17:02:37 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:02:05 | Siyambalanduwa (Heda Oya) | 0.80 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:02:49 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.020 |  |
| 2026-12-24 17:04:52 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.031 |  |
| 2026-12-24 17:02:39 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | -0.071 |  |
| 2026-12-24 17:00:11 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | -0.071 |  |
| 2026-12-24 17:11:22 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.089 |  |
| 2026-12-24 17:05:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.69 | 🟢 Normal | -0.134 |  |
| 2026-12-24 17:07:44 | Kithulgala (Kelani Ganga) | 1.44 | 🟢 Normal | -0.147 |  |
| 2026-12-24 17:02:55 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.148 |  |
| 2026-12-24 17:10:19 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.203 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)