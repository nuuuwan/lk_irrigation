# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_19:13:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,485 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 19:13:20 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.173 | 🔺 Rising |
| 2026-12-05 19:12:22 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.025 |  |
| 2026-12-05 19:11:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.84 | 🟢 Normal | -0.026 |  |
| 2026-12-05 19:10:02 | Urawa (Nilwala Ganga) | 1.57 | 🟢 Normal | -0.023 |  |
| 2026-12-05 19:08:24 | Magura (Kalu Ganga) | 2.50 | 🟢 Normal | -0.065 |  |
| 2026-12-05 19:08:00 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:07:43 | Baddegama (Gin Ganga) | 2.43 | 🟢 Normal | -0.073 |  |
| 2026-12-05 19:07:11 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 19:05:51 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-05 19:05:22 | Ellagawa (Kalu Ganga) | 5.20 | 🟢 Normal | -0.038 |  |
| 2026-12-05 19:04:43 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:04:29 | Giriulla (Maha Oya) | 1.74 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2026-12-05 19:04:28 | Peradeniya (Mahaweli Ganga) | 2.86 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-05 19:04:26 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.029 |  |
| 2026-12-05 19:04:16 | Glencourse (Kelani Ganga) | 9.88 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-05 19:04:04 | Manampitiya (Mahaweli Ganga) | 3.06 | 🟡 Alert | 0.057 | 🔺 Rising |
| 2026-12-05 19:03:58 | Padiyathalawa (Maduru Oya) | 3.75 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-05 19:03:54 | Thawalama (Gin Ganga) | 2.20 | 🟢 Normal | -0.029 |  |
| 2026-12-05 19:03:31 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:03:08 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | -0.030 |  |
| 2026-12-05 19:03:07 | Panadugama (Nilwala Ganga) | 5.08 | 🟡 Alert | 0.136 | 🔺 Rising |
| 2026-12-05 19:03:00 | Kithulgala (Kelani Ganga) | 1.96 | 🟢 Normal | 0.274 | 🔺 Rising |
| 2026-12-05 19:02:54 | Pitabeddara (Nilwala Ganga) | 2.80 | 🟢 Normal | 0.736 | 🔺 Rising |
| 2026-12-05 19:02:38 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:02:26 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 19:02:21 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 19:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:02:15 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-05 19:02:13 | Moragaswewa (Deduru Oya) | 2.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:01:46 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:01:25 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:01:21 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 19:01:05 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 19:01:05 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 19:03:07 | Panadugama (Nilwala Ganga) | 5.08 | 🟡 Alert | 0.136 | 🔺 Rising |
| 2026-12-05 19:04:04 | Manampitiya (Mahaweli Ganga) | 3.06 | 🟡 Alert | 0.057 | 🔺 Rising |
| 2026-12-05 19:07:11 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-05 19:02:54 | Pitabeddara (Nilwala Ganga) | 2.80 | 🟢 Normal | 0.736 | 🔺 Rising |
| 2026-12-05 19:03:00 | Kithulgala (Kelani Ganga) | 1.96 | 🟢 Normal | 0.274 | 🔺 Rising |
| 2026-12-05 19:13:20 | Thaldena (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.173 | 🔺 Rising |
| 2026-12-05 19:04:29 | Giriulla (Maha Oya) | 1.74 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2026-12-05 19:04:28 | Peradeniya (Mahaweli Ganga) | 2.86 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-05 19:03:58 | Padiyathalawa (Maduru Oya) | 3.75 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-05 18:18:30 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-05 19:04:16 | Glencourse (Kelani Ganga) | 9.88 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-05 19:02:21 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 19:01:05 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 19:01:21 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 19:02:26 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 19:02:13 | Moragaswewa (Deduru Oya) | 2.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:01:46 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:08:00 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 19:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:01:25 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:02:38 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:04:43 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:03:31 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 19:05:51 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-12-05 19:02:15 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-05 19:01:05 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.021 |  |
| 2026-12-05 19:10:02 | Urawa (Nilwala Ganga) | 1.57 | 🟢 Normal | -0.023 |  |
| 2026-12-05 19:12:22 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.025 |  |
| 2026-12-05 19:11:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.84 | 🟢 Normal | -0.026 |  |
| 2026-12-05 19:04:26 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.029 |  |
| 2026-12-05 19:03:54 | Thawalama (Gin Ganga) | 2.20 | 🟢 Normal | -0.029 |  |
| 2026-12-05 19:03:08 | Hanwella (Kelani Ganga) | 1.70 | 🟢 Normal | -0.030 |  |
| 2026-12-05 19:05:22 | Ellagawa (Kalu Ganga) | 5.20 | 🟢 Normal | -0.038 |  |
| 2026-12-05 19:08:24 | Magura (Kalu Ganga) | 2.50 | 🟢 Normal | -0.065 |  |
| 2026-12-05 19:07:43 | Baddegama (Gin Ganga) | 2.43 | 🟢 Normal | -0.073 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)