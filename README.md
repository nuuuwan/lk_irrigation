# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_19:31:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,721 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 19:31:23 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:30:39 | Ellagawa (Kalu Ganga) | 4.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:20:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.72 | 🟢 Normal | -0.015 |  |
| 2026-12-22 19:19:34 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:18:43 | Baddegama (Gin Ganga) | 1.05 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-22 19:12:50 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:11:56 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-12-22 19:08:50 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | -0.009 |  |
| 2026-12-22 19:08:29 | Putupaula (Kalu Ganga) | 0.26 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-22 19:07:38 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.027 |  |
| 2026-12-22 19:06:40 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | -0.037 |  |
| 2026-12-22 19:05:16 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-22 19:04:52 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:04:51 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | -0.009 |  |
| 2026-12-22 19:04:44 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-22 19:04:00 | Hanwella (Kelani Ganga) | 1.06 | 🟢 Normal | -0.011 |  |
| 2026-12-22 19:03:55 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | -0.021 |  |
| 2026-12-22 19:03:40 | Rathnapura (Kalu Ganga) | 1.05 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-22 19:03:22 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:03:17 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-22 19:03:14 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:03:12 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:03:04 | Magura (Kalu Ganga) | 1.10 | 🟢 Normal | -0.042 |  |
| 2026-12-22 19:02:57 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-22 19:02:53 | Dunamale (Aththanagalu Oya) | 1.04 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-22 19:02:37 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:02:34 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:02:32 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:02:07 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:01:55 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:01:47 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-22 19:01:30 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:01:18 | Pitabeddara (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:00:51 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:00:10 | Nakkala (Kumbukkan Oya) | 1.11 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 19:11:56 | Thawalama (Gin Ganga) | 1.80 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-12-22 19:05:16 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-22 19:03:17 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-22 19:18:43 | Baddegama (Gin Ganga) | 1.05 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-22 19:02:57 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-22 19:01:47 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-22 19:02:53 | Dunamale (Aththanagalu Oya) | 1.04 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-22 19:04:44 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-22 19:03:40 | Rathnapura (Kalu Ganga) | 1.05 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-22 19:08:29 | Putupaula (Kalu Ganga) | 0.26 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-22 19:00:10 | Nakkala (Kumbukkan Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:00:51 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:19:34 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:01:30 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:01:18 | Pitabeddara (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:02:32 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:30:39 | Ellagawa (Kalu Ganga) | 4.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:31:23 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:01:55 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:03:12 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:02:34 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:03:22 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:02:07 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:04:52 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:02:37 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:12:50 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:03:14 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 19:08:50 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | -0.009 |  |
| 2026-12-22 19:04:51 | Padiyathalawa (Maduru Oya) | 0.88 | 🟢 Normal | -0.009 |  |
| 2026-12-22 18:02:51 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-22 19:04:00 | Hanwella (Kelani Ganga) | 1.06 | 🟢 Normal | -0.011 |  |
| 2026-12-22 19:20:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.72 | 🟢 Normal | -0.015 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-22 19:03:55 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | -0.021 |  |
| 2026-12-22 19:07:38 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | -0.027 |  |
| 2026-12-22 19:06:40 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | -0.037 |  |
| 2026-12-22 19:03:04 | Magura (Kalu Ganga) | 1.10 | 🟢 Normal | -0.042 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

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

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)