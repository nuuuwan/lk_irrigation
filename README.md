# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--29_12:10:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **355,719 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 12:10:33 | Magura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.019 |  |
| 2026-12-29 12:09:49 | Holombuwa (Kelani Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:08:54 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 12:07:33 | Holombuwa (Kelani Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:07:16 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-29 12:06:26 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.092 |  |
| 2026-12-29 12:06:15 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:05:58 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:05:53 | Peradeniya (Mahaweli Ganga) | 1.93 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-29 12:05:50 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:05:12 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | -0.029 |  |
| 2026-12-29 12:04:52 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:04:50 | Rathnapura (Kalu Ganga) | 1.49 | 🟢 Normal | -0.041 |  |
| 2026-12-29 12:04:39 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | -0.028 |  |
| 2026-12-29 12:04:37 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:04:25 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:04:20 | Glencourse (Kelani Ganga) | 9.21 | 🟢 Normal | -0.050 |  |
| 2026-12-29 12:04:19 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:03:55 | Deraniyagala (Kelani Ganga) | 0.39 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:03:41 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:03:29 | Manampitiya (Mahaweli Ganga) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:03:09 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.91 | 🟢 Normal | -0.050 |  |
| 2026-12-29 12:02:48 | Ellagawa (Kalu Ganga) | 5.17 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:02:44 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-29 12:02:42 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.079 |  |
| 2026-12-29 12:02:27 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:02:26 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:02:25 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.021 |  |
| 2026-12-29 12:02:20 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:02:10 | Kuda Oya (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:02:09 | Manampitiya (Mahaweli Ganga) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:01:44 | Yaka Wewa (Ma Oya) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:01:38 | Nakkala (Kumbukkan Oya) | 1.32 | 🟢 Normal | -0.015 |  |
| 2026-12-29 12:01:37 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.071 |  |
| 2026-12-29 12:01:29 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | -0.020 |  |
| 2026-12-29 12:01:21 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:01:14 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:00:43 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:00:27 | Weraganthota (Mahaweli Ganga) | -1.25 | 🟢 Normal | -0.032 |  |
| 2026-12-29 11:33:37 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 11:33:13 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-29 12:07:16 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-29 12:02:44 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-29 12:05:53 | Peradeniya (Mahaweli Ganga) | 1.93 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-29 12:08:54 | Dunamale (Aththanagalu Oya) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-29 12:02:20 | Kithulgala (Kelani Ganga) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:01:44 | Yaka Wewa (Ma Oya) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:04:37 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:06:15 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:04:52 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:05:58 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:00:43 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:05:50 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:03:41 | Badalgama (Maha Oya) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:09:49 | Holombuwa (Kelani Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:03:29 | Manampitiya (Mahaweli Ganga) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:01:21 | Thanthirimale (Malwathu Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:02:27 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:04:25 | Urawa (Nilwala Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:02:26 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-29 12:03:55 | Deraniyagala (Kelani Ganga) | 0.39 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:04:19 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:03:09 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:02:10 | Kuda Oya (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:01:14 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-29 11:00:58 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:02:48 | Ellagawa (Kalu Ganga) | 5.17 | 🟢 Normal | -0.010 |  |
| 2026-12-29 12:01:38 | Nakkala (Kumbukkan Oya) | 1.32 | 🟢 Normal | -0.015 |  |
| 2026-12-29 12:10:33 | Magura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.019 |  |
| 2026-12-29 12:01:29 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | -0.020 |  |
| 2026-12-29 12:02:25 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.021 |  |
| 2026-12-29 12:04:39 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | -0.028 |  |
| 2026-12-29 12:05:12 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | -0.029 |  |
| 2026-12-29 12:00:27 | Weraganthota (Mahaweli Ganga) | -1.25 | 🟢 Normal | -0.032 |  |
| 2026-12-29 12:04:50 | Rathnapura (Kalu Ganga) | 1.49 | 🟢 Normal | -0.041 |  |
| 2026-12-29 12:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.91 | 🟢 Normal | -0.050 |  |
| 2026-12-29 12:04:20 | Glencourse (Kelani Ganga) | 9.21 | 🟢 Normal | -0.050 |  |
| 2026-12-29 12:01:37 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | -0.071 |  |
| 2026-12-29 12:02:42 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.079 |  |
| 2026-12-29 12:06:26 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.092 |  |

## River Water Level Charts by Station

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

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

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)