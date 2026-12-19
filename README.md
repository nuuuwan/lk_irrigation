# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_14:25:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,840 measurements** from **39** stations.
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
| 2026-12-19 14:25:20 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:17:24 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:15:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-19 14:15:01 | Urawa (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-19 14:10:30 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:08:54 | Peradeniya (Mahaweli Ganga) | 2.68 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-19 14:08:25 | Holombuwa (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:07:57 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:06:13 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:04:53 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-19 14:04:53 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:04:45 | Panadugama (Nilwala Ganga) | 3.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 14:04:04 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:03:59 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-19 14:03:39 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:03:14 | Glencourse (Kelani Ganga) | 9.75 | 🟢 Normal | -0.032 |  |
| 2026-12-19 14:03:05 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:03:02 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:02:48 | Thanthirimale (Malwathu Oya) | 2.04 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:02:45 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-19 14:02:33 | Hanwella (Kelani Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:02:31 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:02:16 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.042 |  |
| 2026-12-19 14:02:02 | Manampitiya (Mahaweli Ganga) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:02:00 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:01:52 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:01:46 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.285 | 🔺 Rising |
| 2026-12-19 14:01:43 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:01:41 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:01:39 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:01:34 | Pitabeddara (Nilwala Ganga) | 1.20 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-19 14:01:30 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:01:21 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:01:18 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:00:53 | Weraganthota (Mahaweli Ganga) | -1.21 | 🟢 Normal | -0.157 |  |
| 2026-12-19 14:00:40 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 14:00:24 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-19 14:00:05 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 14:01:46 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.285 | 🔺 Rising |
| 2026-12-19 14:15:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-19 14:08:54 | Peradeniya (Mahaweli Ganga) | 2.68 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-19 14:04:53 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-19 14:01:34 | Pitabeddara (Nilwala Ganga) | 1.20 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-19 14:02:45 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-19 14:15:01 | Urawa (Nilwala Ganga) | 1.29 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-19 14:00:40 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 14:03:59 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-19 14:00:24 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-19 14:04:45 | Panadugama (Nilwala Ganga) | 3.44 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 14:03:05 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:17:24 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:10:30 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:01:43 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:01:39 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:25:20 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-19 13:02:31 | Galgamuwa (Mee Oya) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-19 13:09:58 | Magura (Kalu Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:03:02 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:02:31 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:07:57 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:01:41 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:02:00 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:04:04 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:03:39 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:08:25 | Holombuwa (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:02:02 | Manampitiya (Mahaweli Ganga) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 14:06:13 | Thawalama (Gin Ganga) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:04:53 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:02:48 | Thanthirimale (Malwathu Oya) | 2.04 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:02:33 | Hanwella (Kelani Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:01:21 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:01:18 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:01:52 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | -0.010 |  |
| 2026-12-19 14:00:05 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | -0.011 |  |
| 2026-12-19 14:03:14 | Glencourse (Kelani Ganga) | 9.75 | 🟢 Normal | -0.032 |  |
| 2026-12-19 14:02:16 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.042 |  |
| 2026-12-19 14:00:53 | Weraganthota (Mahaweli Ganga) | -1.21 | 🟢 Normal | -0.157 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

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

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)