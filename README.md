# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--23_09:16:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,230 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 09:16:52 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 09:13:35 | Magura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-23 09:10:54 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:10:28 | Panadugama (Nilwala Ganga) | 3.63 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-12-23 09:09:43 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:09:00 | Rathnapura (Kalu Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:08:35 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:07:43 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-23 09:05:53 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:05:44 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-23 09:05:39 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:05:29 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-23 09:05:04 | Padiyathalawa (Maduru Oya) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:04:31 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-23 09:04:28 | Glencourse (Kelani Ganga) | 9.26 | 🟢 Normal | -0.020 |  |
| 2026-12-23 09:04:08 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | -0.015 |  |
| 2026-12-23 09:03:33 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-23 09:03:25 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:03:19 | Putupaula (Kalu Ganga) | 0.35 | 🟢 Normal | -0.042 |  |
| 2026-12-23 09:03:18 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:03:13 | Thaldena (Mahaweli Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:03:12 | Hanwella (Kelani Ganga) | 1.07 | 🟢 Normal | -0.030 |  |
| 2026-12-23 09:02:52 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 09:02:47 | Kithulgala (Kelani Ganga) | 1.22 | 🟢 Normal | -0.217 |  |
| 2026-12-23 09:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.073 |  |
| 2026-12-23 09:02:40 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:35 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:28 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:17 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:00 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:00 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:01:58 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | -0.020 |  |
| 2026-12-23 09:01:48 | Manampitiya (Mahaweli Ganga) | 1.69 | 🟢 Normal | -0.097 |  |
| 2026-12-23 09:01:35 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:01:32 | Thanthirimale (Malwathu Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-23 09:01:10 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-23 09:00:39 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-23 09:00:32 | Weraganthota (Mahaweli Ganga) | -1.65 | 🟢 Normal | -0.070 |  |
| 2026-12-23 09:00:22 | Moraketiya (Walawe Ganga) | 1.30 | 🟢 Normal | -0.222 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-23 09:10:28 | Panadugama (Nilwala Ganga) | 3.63 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-12-23 09:03:33 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-23 09:13:35 | Magura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-23 09:05:44 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-23 09:01:10 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-23 09:07:43 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-23 09:04:31 | Peradeniya (Mahaweli Ganga) | 2.03 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-23 09:02:52 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-23 09:16:52 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-23 09:03:25 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:28 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:35 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:00 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:10:54 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:17 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:09:43 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:05:04 | Padiyathalawa (Maduru Oya) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:00 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:01:35 | Dunamale (Aththanagalu Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:03:13 | Thaldena (Mahaweli Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:05:53 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:05:39 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:08:35 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:09:00 | Rathnapura (Kalu Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:03:18 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:02:40 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-23 09:01:32 | Thanthirimale (Malwathu Oya) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-23 09:05:29 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-23 09:00:39 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-23 09:04:08 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | -0.015 |  |
| 2026-12-23 09:04:28 | Glencourse (Kelani Ganga) | 9.26 | 🟢 Normal | -0.020 |  |
| 2026-12-23 09:01:58 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | -0.020 |  |
| 2026-12-23 09:03:12 | Hanwella (Kelani Ganga) | 1.07 | 🟢 Normal | -0.030 |  |
| 2026-12-23 09:03:19 | Putupaula (Kalu Ganga) | 0.35 | 🟢 Normal | -0.042 |  |
| 2026-12-23 09:00:32 | Weraganthota (Mahaweli Ganga) | -1.65 | 🟢 Normal | -0.070 |  |
| 2026-12-23 09:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.073 |  |
| 2026-12-23 09:01:48 | Manampitiya (Mahaweli Ganga) | 1.69 | 🟢 Normal | -0.097 |  |
| 2026-12-23 09:02:47 | Kithulgala (Kelani Ganga) | 1.22 | 🟢 Normal | -0.217 |  |
| 2026-12-23 09:00:22 | Moraketiya (Walawe Ganga) | 1.30 | 🟢 Normal | -0.222 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)