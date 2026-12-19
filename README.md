# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_12:16:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,761 measurements** from **39** stations.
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
| 2026-12-19 12:16:39 | Panadugama (Nilwala Ganga) | 3.42 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-19 12:11:57 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:09:53 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 12:08:35 | Holombuwa (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:08:10 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:08:03 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:06:50 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | -0.014 |  |
| 2026-12-19 12:06:36 | Ellagawa (Kalu Ganga) | 4.78 | 🟢 Normal | -0.010 |  |
| 2026-12-19 12:05:44 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:05:02 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-19 12:03:53 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.096 |  |
| 2026-12-19 12:03:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:03:40 | Magura (Kalu Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:03:36 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-19 12:03:20 | Galgamuwa (Mee Oya) | 0.44 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-19 12:03:20 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:03:17 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 12:03:14 | Wellawaya (Kirindi Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:03:09 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:58 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.030 |  |
| 2026-12-19 12:02:57 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-19 12:02:53 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:42 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.069 |  |
| 2026-12-19 12:02:41 | Hanwella (Kelani Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-19 12:02:39 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:35 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:25 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:11 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:10 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-19 12:02:08 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:01 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:01:56 | Weraganthota (Mahaweli Ganga) | -1.11 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-19 12:01:34 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-19 12:01:26 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.011 |  |
| 2026-12-19 12:01:26 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:01:21 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:00:50 | Siyambalanduwa (Heda Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:00:23 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 12:01:56 | Weraganthota (Mahaweli Ganga) | -1.11 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-19 12:02:57 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-19 12:03:36 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-19 12:05:02 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-19 12:03:20 | Galgamuwa (Mee Oya) | 0.44 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-19 12:16:39 | Panadugama (Nilwala Ganga) | 3.42 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-19 12:03:17 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 12:09:53 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 12:03:14 | Wellawaya (Kirindi Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:00:23 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:11 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:01:21 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:03:09 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:39 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:03:40 | Magura (Kalu Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:01:26 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:25 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:11:57 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:08:03 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:00:50 | Siyambalanduwa (Heda Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:08:10 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:03:20 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:05:44 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:35 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:08:35 | Holombuwa (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:08 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:01 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:02:53 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:20:27 | Urawa (Nilwala Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:03:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-19 12:06:36 | Ellagawa (Kalu Ganga) | 4.78 | 🟢 Normal | -0.010 |  |
| 2026-12-19 12:02:41 | Hanwella (Kelani Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-19 12:02:10 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-19 12:01:26 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.011 |  |
| 2026-12-19 12:01:34 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-19 12:06:50 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | -0.014 |  |
| 2026-12-19 12:02:58 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.030 |  |
| 2026-12-19 12:02:42 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.069 |  |
| 2026-12-19 12:03:53 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.096 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)