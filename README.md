# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_21:13:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,860 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 21:13:53 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.169 | 🔺 Rising |
| 2026-12-31 21:12:08 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 21:09:09 | Katharagama (Menik Ganga) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:08:03 | Baddegama (Gin Ganga) | 1.83 | 🟢 Normal | -0.075 |  |
| 2026-12-31 21:07:47 | Manampitiya (Mahaweli Ganga) | 2.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:07:31 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-31 21:07:10 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:06:54 | Panadugama (Nilwala Ganga) | 3.05 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:06:45 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:05:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.36 | 🟢 Normal | -0.020 |  |
| 2026-12-31 21:05:24 | Rathnapura (Kalu Ganga) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-31 21:05:23 | Moragaswewa (Deduru Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:05:21 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:04:43 | Ellagawa (Kalu Ganga) | 4.92 | 🟢 Normal | -0.048 |  |
| 2026-12-31 21:04:37 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.031 |  |
| 2026-12-31 21:04:20 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | -0.030 |  |
| 2026-12-31 21:04:13 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-31 21:04:10 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:04:05 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | -0.011 |  |
| 2026-12-31 21:03:58 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-31 21:03:57 | Badalgama (Maha Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:03:39 | Siyambalanduwa (Heda Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:03:05 | Thanamalwila (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:03:03 | Glencourse (Kelani Ganga) | 8.97 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-31 21:02:48 | Dunamale (Aththanagalu Oya) | 1.62 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-31 21:02:43 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:02:42 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:02:32 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:02:09 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:02:02 | Peradeniya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-31 21:01:58 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:01:52 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-31 21:01:46 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:01:44 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:01:34 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:01:26 | Moragaswewa (Deduru Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:00:31 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 21:13:53 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.169 | 🔺 Rising |
| 2026-12-31 21:02:02 | Peradeniya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-31 21:03:58 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-31 21:02:48 | Dunamale (Aththanagalu Oya) | 1.62 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-31 21:03:03 | Glencourse (Kelani Ganga) | 8.97 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-31 21:04:13 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-31 21:12:08 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 21:01:52 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-31 21:00:31 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:05:23 | Moragaswewa (Deduru Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:01:46 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:01:44 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:02:09 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:02:43 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:05:21 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:01:34 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:09:09 | Katharagama (Menik Ganga) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:03:57 | Badalgama (Maha Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:07:10 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:07:47 | Manampitiya (Mahaweli Ganga) | 2.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:06:45 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:03:05 | Thanamalwila (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-31 21:07:31 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-31 21:02:32 | Magura (Kalu Ganga) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:02:42 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:04:10 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:06:54 | Panadugama (Nilwala Ganga) | 3.05 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:01:58 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:03:39 | Siyambalanduwa (Heda Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-31 21:04:05 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | -0.011 |  |
| 2026-12-31 21:05:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.36 | 🟢 Normal | -0.020 |  |
| 2026-12-31 21:05:24 | Rathnapura (Kalu Ganga) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-31 21:04:20 | Hanwella (Kelani Ganga) | 0.82 | 🟢 Normal | -0.030 |  |
| 2026-12-31 21:04:37 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.031 |  |
| 2026-12-31 21:04:43 | Ellagawa (Kalu Ganga) | 4.92 | 🟢 Normal | -0.048 |  |
| 2026-12-31 21:08:03 | Baddegama (Gin Ganga) | 1.83 | 🟢 Normal | -0.075 |  |
| 2026-12-31 18:00:51 | Weraganthota (Mahaweli Ganga) | -0.61 | 🟢 Normal | -7.875 |  |

## River Water Level Charts by Station

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)