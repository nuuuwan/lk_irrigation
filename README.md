# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_10:22:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,637 measurements** from **39** stations.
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
| 2026-12-29 10:22:20 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:17:49 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:17:35 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.044 |  |
| 2026-12-29 10:10:42 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-29 10:09:00 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:07:10 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-29 10:06:46 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | -0.019 |  |
| 2026-12-29 10:06:38 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:06:22 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:05:26 | Putupaula (Kalu Ganga) | 0.64 | 🟢 Normal | -0.102 |  |
| 2026-12-29 10:05:19 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-29 10:05:15 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:05:15 | Magura (Kalu Ganga) | 1.93 | 🟢 Normal | -0.032 |  |
| 2026-12-29 10:05:09 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.052 |  |
| 2026-12-29 10:05:06 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | -0.030 |  |
| 2026-12-29 10:04:55 | Holombuwa (Kelani Ganga) | 0.37 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-29 10:04:28 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:04:22 | Pitabeddara (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.139 |  |
| 2026-12-29 10:03:17 | Yaka Wewa (Ma Oya) | 0.69 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-29 10:03:10 | Moragaswewa (Deduru Oya) | 0.56 | 🟢 Normal | -0.020 |  |
| 2026-12-29 10:03:05 | Peradeniya (Mahaweli Ganga) | 1.81 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-29 10:02:57 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-29 10:02:42 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:42 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:32 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-29 10:02:29 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:27 | Siyambalanduwa (Heda Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:25 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-29 10:02:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.01 | 🟢 Normal | -0.030 |  |
| 2026-12-29 10:02:14 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:14 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.020 |  |
| 2026-12-29 10:02:08 | Nakkala (Kumbukkan Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-29 10:01:49 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.097 |  |
| 2026-12-29 10:01:39 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.121 |  |
| 2026-12-29 10:01:30 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:01:24 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:01:24 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | -0.011 |  |
| 2026-12-29 10:00:59 | Manampitiya (Mahaweli Ganga) | 2.15 | 🟢 Normal | 0.053 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 10:03:05 | Peradeniya (Mahaweli Ganga) | 1.81 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-29 10:00:59 | Manampitiya (Mahaweli Ganga) | 2.15 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-29 10:04:55 | Holombuwa (Kelani Ganga) | 0.37 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-29 10:03:17 | Yaka Wewa (Ma Oya) | 0.69 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-29 10:10:42 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-29 10:02:32 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-29 10:07:10 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-29 09:00:24 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:14 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:06:22 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:42 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:06:38 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:04:28 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:09:00 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:27 | Siyambalanduwa (Heda Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:22:20 | Dunamale (Aththanagalu Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:29 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:05:15 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:42 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:17:49 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:01:24 | Kuda Oya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:01:30 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-29 10:02:08 | Nakkala (Kumbukkan Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-29 10:02:57 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-29 10:02:25 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-29 10:01:24 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | -0.011 |  |
| 2026-12-29 10:06:46 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | -0.019 |  |
| 2026-12-29 10:05:19 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-29 10:02:14 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.020 |  |
| 2026-12-29 10:03:10 | Moragaswewa (Deduru Oya) | 0.56 | 🟢 Normal | -0.020 |  |
| 2026-12-29 10:05:06 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | -0.030 |  |
| 2026-12-29 10:02:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.01 | 🟢 Normal | -0.030 |  |
| 2026-12-29 10:05:15 | Magura (Kalu Ganga) | 1.93 | 🟢 Normal | -0.032 |  |
| 2026-12-29 10:17:35 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.044 |  |
| 2026-12-29 10:05:09 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.052 |  |
| 2026-12-29 10:01:49 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.097 |  |
| 2026-12-29 10:05:26 | Putupaula (Kalu Ganga) | 0.64 | 🟢 Normal | -0.102 |  |
| 2026-12-29 10:01:39 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.121 |  |
| 2026-12-29 10:04:22 | Pitabeddara (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.139 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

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

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)