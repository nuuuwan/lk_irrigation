# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_07:30:32-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,245 measurements** from **39** stations.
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
| 2026-12-22 07:30:32 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:23:26 | Baddegama (Gin Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:20:04 | Panadugama (Nilwala Ganga) | 3.08 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:19:18 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-22 07:10:50 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.009 |  |
| 2026-12-22 07:10:25 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:09:17 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:08:36 | Siyambalanduwa (Heda Oya) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-22 07:07:21 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:07:08 | Glencourse (Kelani Ganga) | 9.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-22 07:07:04 | Hanwella (Kelani Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:06:50 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.019 |  |
| 2026-12-22 07:06:09 | Rathnapura (Kalu Ganga) | 1.07 | 🟢 Normal | -0.009 |  |
| 2026-12-22 07:05:50 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:05:16 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 07:05:06 | Badalgama (Maha Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:03:39 | Moraketiya (Walawe Ganga) | 1.77 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-22 07:03:31 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:03:12 | Putupaula (Kalu Ganga) | 0.34 | 🟢 Normal | -0.136 |  |
| 2026-12-22 07:03:04 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:03:03 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 07:03:03 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:02:45 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.041 |  |
| 2026-12-22 07:02:41 | Ellagawa (Kalu Ganga) | 4.56 | 🟢 Normal | -0.011 |  |
| 2026-12-22 07:02:40 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:02:37 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:02:30 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.190 | 🔺 Rising |
| 2026-12-22 07:02:28 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:02:23 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.129 |  |
| 2026-12-22 07:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.01 | 🟢 Normal | -0.068 |  |
| 2026-12-22 07:02:02 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.034 |  |
| 2026-12-22 07:01:48 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:01:42 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:01:34 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.054 |  |
| 2026-12-22 07:01:27 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:00:47 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:00:12 | Magura (Kalu Ganga) | 1.15 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 07:02:30 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.190 | 🔺 Rising |
| 2026-12-22 07:03:39 | Moraketiya (Walawe Ganga) | 1.77 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-22 07:07:08 | Glencourse (Kelani Ganga) | 9.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-22 07:19:18 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-22 07:03:03 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 07:05:16 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 07:01:42 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:30:32 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:00:47 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:01:27 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:01:48 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 06:00:31 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:04:54 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:00:12 | Magura (Kalu Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:07:21 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:07:04 | Hanwella (Kelani Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:03:31 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:23:26 | Baddegama (Gin Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:20:04 | Panadugama (Nilwala Ganga) | 3.08 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:09:17 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:02:37 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:05:50 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:05:06 | Badalgama (Maha Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:03:03 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:02:28 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:10:25 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:02:40 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:03:04 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 07:10:50 | Pitabeddara (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.009 |  |
| 2026-12-22 07:06:09 | Rathnapura (Kalu Ganga) | 1.07 | 🟢 Normal | -0.009 |  |
| 2026-12-22 07:08:36 | Siyambalanduwa (Heda Oya) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-22 07:02:41 | Ellagawa (Kalu Ganga) | 4.56 | 🟢 Normal | -0.011 |  |
| 2026-12-22 07:06:50 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.019 |  |
| 2026-12-22 07:02:02 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.034 |  |
| 2026-12-22 07:02:45 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.041 |  |
| 2026-12-22 07:01:34 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.054 |  |
| 2026-12-22 07:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.01 | 🟢 Normal | -0.068 |  |
| 2026-12-22 07:02:23 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.129 |  |
| 2026-12-22 07:03:12 | Putupaula (Kalu Ganga) | 0.34 | 🟢 Normal | -0.136 |  |

## River Water Level Charts by Station

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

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

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)