# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_03:18:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,418 measurements** from **39** stations.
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
| 2026-12-19 03:18:59 | Urawa (Nilwala Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:14:13 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.054 |  |
| 2026-12-19 03:13:17 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:13:16 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:13:14 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:13:13 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-19 03:11:03 | Holombuwa (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:10:34 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.128 |  |
| 2026-12-19 03:08:01 | Baddegama (Gin Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:07:23 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-19 03:07:14 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-19 03:06:51 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:06:36 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 03:06:32 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.037 |  |
| 2026-12-19 03:06:20 | Ellagawa (Kalu Ganga) | 4.87 | 🟢 Normal | -0.009 |  |
| 2026-12-19 03:05:05 | Manampitiya (Mahaweli Ganga) | 2.43 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-19 03:04:44 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | -0.010 |  |
| 2026-12-19 03:04:38 | Rathnapura (Kalu Ganga) | 1.27 | 🟢 Normal | -0.011 |  |
| 2026-12-19 03:04:06 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | -0.050 |  |
| 2026-12-19 03:04:02 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:03:59 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-19 03:03:41 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-19 03:03:40 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:03:38 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:03:22 | Dunamale (Aththanagalu Oya) | 1.50 | 🟢 Normal | -0.040 |  |
| 2026-12-19 03:03:21 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:03:15 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:02:40 | Moraketiya (Walawe Ganga) | 1.69 | 🟢 Normal | -0.011 |  |
| 2026-12-19 03:02:10 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | -0.020 |  |
| 2026-12-19 03:02:08 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:02:00 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:01:49 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-19 03:01:06 | Peradeniya (Mahaweli Ganga) | 2.52 | 🟢 Normal | -0.041 |  |
| 2026-12-19 03:01:01 | Nakkala (Kumbukkan Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:00:50 | Magura (Kalu Ganga) | 1.31 | 🟢 Normal | -0.005 |  |
| 2026-12-19 02:56:27 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | -0.128 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 18:01:35 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-19 03:05:05 | Manampitiya (Mahaweli Ganga) | 2.43 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-19 03:03:41 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-19 03:13:13 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-19 03:07:14 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-19 03:07:23 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-19 03:06:36 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 03:03:38 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:01:01 | Nakkala (Kumbukkan Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:04:02 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:06:51 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:03:21 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 01:01:05 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-18 18:05:14 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:13:17 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:02:08 | Hanwella (Kelani Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:03:40 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:08:01 | Baddegama (Gin Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:02:00 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:11:03 | Holombuwa (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:18:59 | Urawa (Nilwala Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-19 00:01:36 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-19 03:00:50 | Magura (Kalu Ganga) | 1.31 | 🟢 Normal | -0.005 |  |
| 2026-12-19 03:06:20 | Ellagawa (Kalu Ganga) | 4.87 | 🟢 Normal | -0.009 |  |
| 2026-12-19 03:04:44 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | -0.010 |  |
| 2026-12-19 03:01:49 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-19 03:03:59 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-18 18:02:23 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-12-19 03:02:40 | Moraketiya (Walawe Ganga) | 1.69 | 🟢 Normal | -0.011 |  |
| 2026-12-19 03:04:38 | Rathnapura (Kalu Ganga) | 1.27 | 🟢 Normal | -0.011 |  |
| 2026-12-19 03:02:10 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | -0.020 |  |
| 2026-12-19 03:06:32 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.037 |  |
| 2026-12-19 00:05:10 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.039 |  |
| 2026-12-19 03:03:22 | Dunamale (Aththanagalu Oya) | 1.50 | 🟢 Normal | -0.040 |  |
| 2026-12-19 03:01:06 | Peradeniya (Mahaweli Ganga) | 2.52 | 🟢 Normal | -0.041 |  |
| 2026-12-19 03:04:06 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | -0.050 |  |
| 2026-12-19 02:02:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.10 | 🟢 Normal | -0.050 |  |
| 2026-12-19 03:14:13 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.054 |  |
| 2026-12-19 03:10:34 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.128 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)