# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_03:20:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,579 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 03:20:57 | Panadugama (Nilwala Ganga) | 5.57 | 🟡 Alert | -0.016 |  |
| 2026-12-08 03:16:34 | Putupaula (Kalu Ganga) | 0.89 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-08 03:14:51 | Nagalagam Street (Kelani Ganga) | 0.82 | 🟢 Normal | -0.027 |  |
| 2026-12-08 03:13:27 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:12:11 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-08 03:11:44 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-08 03:08:41 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:08:14 | Holombuwa (Kelani Ganga) | 1.40 | 🟢 Normal | -0.125 |  |
| 2026-12-08 03:08:03 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | -60.000 |  |
| 2026-12-08 03:08:00 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | -60.000 |  |
| 2026-12-08 03:07:51 | Badalgama (Maha Oya) | 4.65 | 🟢 Normal | -0.124 |  |
| 2026-12-08 03:07:42 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:07:13 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:06:57 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | -0.019 |  |
| 2026-12-08 03:06:08 | Moragaswewa (Deduru Oya) | 5.08 | 🟡 Alert | 0.075 | 🔺 Rising |
| 2026-12-08 03:05:58 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:05:06 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | -0.025 |  |
| 2026-12-08 03:04:54 | Kithulgala (Kelani Ganga) | 1.88 | 🟢 Normal | -0.049 |  |
| 2026-12-08 03:04:20 | Thawalama (Gin Ganga) | 2.04 | 🟢 Normal | -0.060 |  |
| 2026-12-08 03:04:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.029 |  |
| 2026-12-08 03:04:08 | Hanwella (Kelani Ganga) | 3.20 | 🟢 Normal | -0.029 |  |
| 2026-12-08 03:03:59 | Giriulla (Maha Oya) | 3.38 | 🟢 Normal | -0.164 |  |
| 2026-12-08 03:03:37 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-08 03:03:31 | Nawalapitiya (Mahaweli Ganga) | 1.47 | 🟢 Normal | -0.011 |  |
| 2026-12-08 03:03:20 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-08 03:02:41 | Thalgahagoda (Nilwala Ganga) | 1.73 | 🟠 Minor Flood | 0.024 | 🔺 Rising |
| 2026-12-08 03:02:18 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.054 |  |
| 2026-12-08 03:02:16 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | -0.923 |  |
| 2026-12-08 03:02:12 | Peradeniya (Mahaweli Ganga) | 3.51 | 🟢 Normal | -0.089 |  |
| 2026-12-08 03:02:03 | Horowpothana (Yan Oya) | 6.63 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-08 03:01:26 | Padiyathalawa (Maduru Oya) | 1.95 | 🟢 Normal | 0.368 | 🔺 Rising |
| 2026-12-08 03:01:25 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.043 |  |
| 2026-12-08 03:01:22 | Nakkala (Kumbukkan Oya) | 2.87 | 🟢 Normal | -0.010 |  |
| 2026-12-08 03:00:49 | Glencourse (Kelani Ganga) | 11.25 | 🟢 Normal | -0.051 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 03:02:41 | Thalgahagoda (Nilwala Ganga) | 1.73 | 🟠 Minor Flood | 0.024 | 🔺 Rising |
| 2026-12-08 02:37:10 | Manampitiya (Mahaweli Ganga) | 5.28 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 03:06:08 | Moragaswewa (Deduru Oya) | 5.08 | 🟡 Alert | 0.075 | 🔺 Rising |
| 2026-12-08 03:02:03 | Horowpothana (Yan Oya) | 6.63 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-08 03:20:57 | Panadugama (Nilwala Ganga) | 5.57 | 🟡 Alert | -0.016 |  |
| 2026-12-08 03:01:26 | Padiyathalawa (Maduru Oya) | 1.95 | 🟢 Normal | 0.368 | 🔺 Rising |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-08 03:11:44 | Rathnapura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-08 02:03:30 | Moraketiya (Walawe Ganga) | 2.74 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 03:12:11 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-08 03:16:34 | Putupaula (Kalu Ganga) | 0.89 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-08 03:13:27 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:07:13 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:07:42 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:05:58 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:08:41 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-08 03:03:37 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-08 03:01:22 | Nakkala (Kumbukkan Oya) | 2.87 | 🟢 Normal | -0.010 |  |
| 2026-12-08 03:03:20 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-08 03:03:31 | Nawalapitiya (Mahaweli Ganga) | 1.47 | 🟢 Normal | -0.011 |  |
| 2026-12-08 03:06:57 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | -0.019 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-08 03:05:06 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | -0.025 |  |
| 2026-12-08 03:14:51 | Nagalagam Street (Kelani Ganga) | 0.82 | 🟢 Normal | -0.027 |  |
| 2026-12-08 03:04:08 | Hanwella (Kelani Ganga) | 3.20 | 🟢 Normal | -0.029 |  |
| 2026-12-08 03:04:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.029 |  |
| 2026-12-08 03:01:25 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | -0.043 |  |
| 2026-12-08 03:04:54 | Kithulgala (Kelani Ganga) | 1.88 | 🟢 Normal | -0.049 |  |
| 2026-12-08 03:00:49 | Glencourse (Kelani Ganga) | 11.25 | 🟢 Normal | -0.051 |  |
| 2026-12-08 03:02:18 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.054 |  |
| 2026-12-08 03:04:20 | Thawalama (Gin Ganga) | 2.04 | 🟢 Normal | -0.060 |  |
| 2026-12-08 03:02:12 | Peradeniya (Mahaweli Ganga) | 3.51 | 🟢 Normal | -0.089 |  |
| 2026-12-08 02:03:53 | Siyambalanduwa (Heda Oya) | 2.21 | 🟢 Normal | -0.110 |  |
| 2026-12-08 03:07:51 | Badalgama (Maha Oya) | 4.65 | 🟢 Normal | -0.124 |  |
| 2026-12-08 03:08:14 | Holombuwa (Kelani Ganga) | 1.40 | 🟢 Normal | -0.125 |  |
| 2026-12-08 03:03:59 | Giriulla (Maha Oya) | 3.38 | 🟢 Normal | -0.164 |  |
| 2026-12-08 03:02:16 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | -0.923 |  |
| 2026-12-08 03:08:03 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | -60.000 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)