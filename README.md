# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_04:22:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,133 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 04:22:54 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | -0.010 |  |
| 2026-12-22 04:21:59 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:17:38 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:12:49 | Baddegama (Gin Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:10:53 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-22 04:10:12 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.045 |  |
| 2026-12-22 04:08:53 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:08:18 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:06:26 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.034 |  |
| 2026-12-22 04:06:07 | Glencourse (Kelani Ganga) | 9.51 | 🟢 Normal | -0.068 |  |
| 2026-12-22 04:06:03 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:05:31 | Rathnapura (Kalu Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:05:22 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:05:21 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:05:20 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.029 |  |
| 2026-12-22 04:04:55 | Thawalama (Gin Ganga) | 1.43 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-22 04:04:28 | Badalgama (Maha Oya) | 2.47 | 🟢 Normal | -0.005 |  |
| 2026-12-22 04:04:07 | Peradeniya (Mahaweli Ganga) | 2.14 | 🟢 Normal | -0.051 |  |
| 2026-12-22 04:03:58 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:03:52 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-22 04:03:45 | Hanwella (Kelani Ganga) | 1.15 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-22 04:03:27 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:03:22 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:03:07 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-22 04:02:25 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:01:39 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:01:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:01:36 | Ellagawa (Kalu Ganga) | 4.55 | 🟢 Normal | -0.021 |  |
| 2026-12-22 04:01:16 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:00:49 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:00:39 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:00:35 | Magura (Kalu Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-22 04:00:33 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.300 | 🔺 Rising |
| 2026-12-22 04:00:15 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 04:00:33 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.300 | 🔺 Rising |
| 2026-12-22 04:10:53 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-22 04:04:55 | Thawalama (Gin Ganga) | 1.43 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-22 04:03:45 | Hanwella (Kelani Ganga) | 1.15 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-22 04:03:52 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-22 04:05:22 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:00:39 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:00:49 | Nakkala (Kumbukkan Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:02:25 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:01:16 | Nawalapitiya (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:01:36 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:03:27 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:17:38 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-21 18:04:54 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:01:39 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 03:03:37 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:12:49 | Baddegama (Gin Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:21:59 | Padiyathalawa (Maduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:03:58 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:08:53 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-22 03:06:02 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:06:03 | Holombuwa (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:05:31 | Rathnapura (Kalu Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:08:18 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-22 03:01:20 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 03:02:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-22 04:04:28 | Badalgama (Maha Oya) | 2.47 | 🟢 Normal | -0.005 |  |
| 2026-12-22 04:22:54 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | -0.010 |  |
| 2026-12-22 04:00:35 | Magura (Kalu Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-22 04:03:07 | Siyambalanduwa (Heda Oya) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-21 18:02:26 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | -0.020 |  |
| 2026-12-22 04:01:36 | Ellagawa (Kalu Ganga) | 4.55 | 🟢 Normal | -0.021 |  |
| 2026-12-22 04:05:20 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.029 |  |
| 2026-12-22 04:06:26 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.034 |  |
| 2026-12-21 18:03:03 | Weraganthota (Mahaweli Ganga) | -1.62 | 🟢 Normal | -0.041 |  |
| 2026-12-22 04:10:12 | Deraniyagala (Kelani Ganga) | 0.47 | 🟢 Normal | -0.045 |  |
| 2026-12-22 04:04:07 | Peradeniya (Mahaweli Ganga) | 2.14 | 🟢 Normal | -0.051 |  |
| 2026-12-22 03:02:37 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | -0.055 |  |
| 2026-12-22 04:06:07 | Glencourse (Kelani Ganga) | 9.51 | 🟢 Normal | -0.068 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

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

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)