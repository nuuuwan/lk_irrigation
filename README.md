# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_10:13:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,683 measurements** from **39** stations.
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
| 2026-12-19 10:13:59 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:13:34 | Urawa (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.017 |  |
| 2026-12-19 10:12:16 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:09:23 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-19 10:08:39 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:07:36 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:07:08 | Peradeniya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 10:07:01 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:05:32 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | -0.009 |  |
| 2026-12-19 10:05:31 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.014 |  |
| 2026-12-19 10:05:27 | Glencourse (Kelani Ganga) | 9.76 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-19 10:05:18 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 10:05:01 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:04:28 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:04:15 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:04:06 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-19 10:04:01 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:04:00 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:03:19 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-19 10:03:09 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:02:53 | Hanwella (Kelani Ganga) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:02:49 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:02:42 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:02:28 | Ellagawa (Kalu Ganga) | 4.79 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:02:27 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:02:09 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.024 |  |
| 2026-12-19 10:02:08 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:02:05 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:01:59 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-19 10:01:59 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:01:43 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:01:37 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:01:21 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 10:01:09 | Magura (Kalu Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:01:08 | Weraganthota (Mahaweli Ganga) | -1.14 | 🟢 Normal | -0.121 |  |
| 2026-12-19 10:00:44 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 10:00:32 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | -0.005 |  |
| 2026-12-19 10:00:24 | Siyambalanduwa (Heda Oya) | 0.92 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 10:03:19 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-19 10:09:23 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-19 10:04:06 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-19 10:05:27 | Glencourse (Kelani Ganga) | 9.76 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-19 10:01:59 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-19 10:00:44 | Manampitiya (Mahaweli Ganga) | 2.53 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 10:05:18 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 10:01:21 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 10:07:08 | Peradeniya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 10:01:37 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:02:05 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:12:16 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:02:42 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:01:43 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:01:09 | Magura (Kalu Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:05:01 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:02:27 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:07:01 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:08:39 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:13:59 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:02:08 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:01:59 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:04:28 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:07:36 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:04:15 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-19 10:00:32 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | -0.005 |  |
| 2026-12-19 10:05:32 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | -0.009 |  |
| 2026-12-19 10:04:00 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:02:49 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:02:53 | Hanwella (Kelani Ganga) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:03:09 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:04:01 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:02:28 | Ellagawa (Kalu Ganga) | 4.79 | 🟢 Normal | -0.010 |  |
| 2026-12-19 10:05:31 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.014 |  |
| 2026-12-19 10:13:34 | Urawa (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.017 |  |
| 2026-12-19 10:00:24 | Siyambalanduwa (Heda Oya) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-19 10:02:09 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.024 |  |
| 2026-12-19 09:01:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | -0.083 |  |
| 2026-12-19 10:01:08 | Weraganthota (Mahaweli Ganga) | -1.14 | 🟢 Normal | -0.121 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)