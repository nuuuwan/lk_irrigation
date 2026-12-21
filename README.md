# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_12:08:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,549 measurements** from **39** stations.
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
| 2026-12-21 12:08:56 | Magura (Kalu Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:07:12 | Glencourse (Kelani Ganga) | 9.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:06:32 | Pitabeddara (Nilwala Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:06:25 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:05:40 | Manampitiya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:04:59 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:04:55 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 12:04:37 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:04:27 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:04:23 | Thawalama (Gin Ganga) | 1.46 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-21 12:04:09 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:03:18 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.020 |  |
| 2026-12-21 12:03:13 | Panadugama (Nilwala Ganga) | 3.22 | 🟢 Normal | -0.031 |  |
| 2026-12-21 12:03:11 | Hanwella (Kelani Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-21 12:03:10 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:03:08 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:03:08 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:03:06 | Thanthirimale (Malwathu Oya) | 1.56 | 🟢 Normal | -0.039 |  |
| 2026-12-21 12:03:02 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.011 |  |
| 2026-12-21 12:02:59 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-21 12:02:59 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-21 12:02:51 | Siyambalanduwa (Heda Oya) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:49 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-21 12:02:47 | Padiyathalawa (Maduru Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:32 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-21 12:02:32 | Baddegama (Gin Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:30 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.88 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 12:02:14 | Badalgama (Maha Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:07 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2026-12-21 12:02:06 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:01:24 | Dunamale (Aththanagalu Oya) | 1.06 | 🟢 Normal | -0.011 |  |
| 2026-12-21 12:01:20 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:01:17 | Ellagawa (Kalu Ganga) | 4.63 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:01:05 | Nakkala (Kumbukkan Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:00:45 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:00:11 | Weraganthota (Mahaweli Ganga) | -1.46 | 🟢 Normal | -0.081 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 12:02:59 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-21 12:04:23 | Thawalama (Gin Ganga) | 1.46 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-21 12:02:32 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-21 12:02:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.88 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-21 12:04:55 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 12:04:09 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:00:45 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:01:05 | Nakkala (Kumbukkan Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:03:10 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:01:20 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:06 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:03:08 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:08:56 | Magura (Kalu Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:06:32 | Pitabeddara (Nilwala Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:30 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:01:17 | Ellagawa (Kalu Ganga) | 4.63 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:32 | Baddegama (Gin Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:47 | Padiyathalawa (Maduru Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:04:37 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:07:12 | Glencourse (Kelani Ganga) | 9.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:03:08 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:51 | Siyambalanduwa (Heda Oya) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:14 | Badalgama (Maha Oya) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:04:27 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:05:40 | Manampitiya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:04:59 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-21 11:03:30 | Urawa (Nilwala Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:06:25 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-21 12:02:07 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2026-12-21 12:02:49 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-21 12:03:11 | Hanwella (Kelani Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-21 12:02:59 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-21 12:01:24 | Dunamale (Aththanagalu Oya) | 1.06 | 🟢 Normal | -0.011 |  |
| 2026-12-21 12:03:02 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.011 |  |
| 2026-12-21 12:03:18 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.020 |  |
| 2026-12-21 12:03:13 | Panadugama (Nilwala Ganga) | 3.22 | 🟢 Normal | -0.031 |  |
| 2026-12-21 12:03:06 | Thanthirimale (Malwathu Oya) | 1.56 | 🟢 Normal | -0.039 |  |
| 2026-12-21 12:00:11 | Weraganthota (Mahaweli Ganga) | -1.46 | 🟢 Normal | -0.081 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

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

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)