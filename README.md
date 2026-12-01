# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_06:33:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,404 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **44** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 06:33:22 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:19:11 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:13:21 | Moragaswewa (Deduru Oya) | 0.60 | 🟢 Normal | -0.121 |  |
| 2026-12-01 06:11:03 | Thalgahagoda (Nilwala Ganga) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:09:43 | Thalgahagoda (Nilwala Ganga) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:09:37 | Panadugama (Nilwala Ganga) | 4.86 | 🟢 Normal | -0.040 |  |
| 2026-12-01 06:09:29 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 06:06:28 | Badalgama (Maha Oya) | 2.70 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:06:14 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.065 |  |
| 2026-12-01 06:05:31 | Baddegama (Gin Ganga) | 1.99 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-01 06:05:27 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:05:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.59 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-01 06:05:11 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-01 06:05:01 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-01 06:05:01 | Putupaula (Kalu Ganga) | 1.00 | 🟢 Normal | -0.055 |  |
| 2026-12-01 06:04:50 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:04:25 | Pitabeddara (Nilwala Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:04:04 | Padiyathalawa (Maduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:04:02 | Padiyathalawa (Maduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:04:01 | Padiyathalawa (Maduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:03:34 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:03:33 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.529 | 🔺 Rising |
| 2026-12-01 06:03:27 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.019 |  |
| 2026-12-01 06:03:26 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:03:19 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.020 |  |
| 2026-12-01 06:03:17 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:03:10 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:02:44 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 06:02:32 | Magura (Kalu Ganga) | 2.69 | 🟢 Normal | -0.145 |  |
| 2026-12-01 06:02:30 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.060 |  |
| 2026-12-01 06:02:18 | Nakkala (Kumbukkan Oya) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:02:08 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:01:43 | Weraganthota (Mahaweli Ganga) | -2.05 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-01 06:01:42 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.153 |  |
| 2026-12-01 06:01:37 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:01:11 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | -0.016 |  |
| 2026-12-01 06:01:06 | Manampitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-01 06:00:53 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:00:43 | Horowpothana (Yan Oya) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:00:09 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:58:05 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-01 05:54:29 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.529 | 🔺 Rising |
| 2026-12-01 05:53:26 | Moragaswewa (Deduru Oya) | 0.64 | 🟢 Normal | -0.121 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 06:03:33 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.529 | 🔺 Rising |
| 2026-12-01 06:05:11 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-01 06:05:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.59 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-01 06:01:43 | Weraganthota (Mahaweli Ganga) | -2.05 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-01 06:05:31 | Baddegama (Gin Ganga) | 1.99 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-01 06:05:01 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-01 06:02:44 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 06:09:29 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 06:00:53 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:02:18 | Nakkala (Kumbukkan Oya) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:03:17 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:03:34 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:04:25 | Pitabeddara (Nilwala Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:33:22 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:04:04 | Padiyathalawa (Maduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:04:50 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:19:11 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:02:08 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:00:09 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:11:03 | Thalgahagoda (Nilwala Ganga) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-01 06:06:28 | Badalgama (Maha Oya) | 2.70 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:03:10 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:05:27 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:01:37 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:00:43 | Horowpothana (Yan Oya) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-12-01 06:01:11 | Holombuwa (Kelani Ganga) | 0.73 | 🟢 Normal | -0.016 |  |
| 2026-12-01 06:03:27 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.019 |  |
| 2026-12-01 06:03:19 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.020 |  |
| 2026-12-01 06:01:06 | Manampitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-01 06:09:37 | Panadugama (Nilwala Ganga) | 4.86 | 🟢 Normal | -0.040 |  |
| 2026-12-01 06:05:01 | Putupaula (Kalu Ganga) | 1.00 | 🟢 Normal | -0.055 |  |
| 2026-12-01 06:02:30 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.060 |  |
| 2026-12-01 06:06:14 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.065 |  |
| 2026-12-01 06:13:21 | Moragaswewa (Deduru Oya) | 0.60 | 🟢 Normal | -0.121 |  |
| 2026-12-01 06:02:32 | Magura (Kalu Ganga) | 2.69 | 🟢 Normal | -0.145 |  |
| 2026-12-01 06:01:42 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.153 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)