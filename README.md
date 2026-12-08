# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_08:04:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,752 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Moragaswewa — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 08:04:39 | Siyambalanduwa (Heda Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:04:14 | Rathnapura (Kalu Ganga) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:04:08 | Nakkala (Kumbukkan Oya) | 2.13 | 🟢 Normal | -0.402 |  |
| 2026-12-08 08:03:52 | Hanwella (Kelani Ganga) | 2.90 | 🟢 Normal | -0.069 |  |
| 2026-12-08 08:03:49 | Ellagawa (Kalu Ganga) | 5.37 | 🟢 Normal | -0.010 |  |
| 2026-12-08 08:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:03:40 | Thaldena (Mahaweli Ganga) | 1.39 | 🟢 Normal | 0.165 | 🔺 Rising |
| 2026-12-08 08:03:36 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | -0.020 |  |
| 2026-12-08 08:03:18 | Padiyathalawa (Maduru Oya) | 2.70 | 🟢 Normal | 0.419 | 🔺 Rising |
| 2026-12-08 08:03:17 | Nawalapitiya (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.020 |  |
| 2026-12-08 08:03:06 | Giriulla (Maha Oya) | 2.95 | 🟢 Normal | -0.060 |  |
| 2026-12-08 08:02:53 | Moragaswewa (Deduru Oya) | 5.20 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-08 08:02:46 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 08:02:06 | Panadugama (Nilwala Ganga) | 5.30 | 🟡 Alert | -0.070 |  |
| 2026-12-08 08:02:03 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:01:32 | Horowpothana (Yan Oya) | 6.81 | 🟡 Alert | 0.066 | 🔺 Rising |
| 2026-12-08 08:01:30 | Thanthirimale (Malwathu Oya) | 2.87 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 08:00:29 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:00:11 | Weraganthota (Mahaweli Ganga) | 0.31 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-08 07:59:50 | Moraketiya (Walawe Ganga) | 1.92 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 07:31:16 | Pitabeddara (Nilwala Ganga) | 1.55 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 07:27:22 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-08 07:15:52 | Baddegama (Gin Ganga) | 2.15 | 🟢 Normal | -0.025 |  |
| 2026-12-08 07:14:54 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-08 07:14:51 | Rathnapura (Kalu Ganga) | 1.89 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 07:00:33 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 07:00:58 | Manampitiya (Mahaweli Ganga) | 5.12 | 🟠 Minor Flood | -0.103 |  |
| 2026-12-08 08:01:32 | Horowpothana (Yan Oya) | 6.81 | 🟡 Alert | 0.066 | 🔺 Rising |
| 2026-12-08 08:02:53 | Moragaswewa (Deduru Oya) | 5.20 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-08 08:02:06 | Panadugama (Nilwala Ganga) | 5.30 | 🟡 Alert | -0.070 |  |
| 2026-12-08 08:03:18 | Padiyathalawa (Maduru Oya) | 2.70 | 🟢 Normal | 0.419 | 🔺 Rising |
| 2026-12-08 08:03:40 | Thaldena (Mahaweli Ganga) | 1.39 | 🟢 Normal | 0.165 | 🔺 Rising |
| 2026-12-08 07:07:41 | Galgamuwa (Mee Oya) | 4.19 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-08 07:10:41 | Holombuwa (Kelani Ganga) | 1.42 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-08 08:00:11 | Weraganthota (Mahaweli Ganga) | 0.31 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-08 08:01:30 | Thanthirimale (Malwathu Oya) | 2.87 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 07:59:50 | Moraketiya (Walawe Ganga) | 1.92 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 08:02:46 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 07:10:19 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-08 07:06:05 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 07:03:53 | Yaka Wewa (Ma Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 07:14:54 | Magura (Kalu Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-08 07:02:50 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:00:29 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:04:39 | Siyambalanduwa (Heda Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:04:14 | Rathnapura (Kalu Ganga) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-12-08 07:27:22 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:02:03 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-08 08:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 0.000 |  |
| 2026-12-08 07:08:24 | Katharagama (Menik Ganga) | 0.51 | 🟢 Normal | -0.009 |  |
| 2026-12-08 07:07:08 | Peradeniya (Mahaweli Ganga) | 3.20 | 🟢 Normal | -0.010 |  |
| 2026-12-08 07:04:15 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-08 07:03:40 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-08 08:03:49 | Ellagawa (Kalu Ganga) | 5.37 | 🟢 Normal | -0.010 |  |
| 2026-12-08 08:03:36 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | -0.020 |  |
| 2026-12-08 08:03:17 | Nawalapitiya (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.020 |  |
| 2026-12-08 07:15:52 | Baddegama (Gin Ganga) | 2.15 | 🟢 Normal | -0.025 |  |
| 2026-12-08 07:12:01 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | -0.026 |  |
| 2026-12-08 07:05:49 | Glencourse (Kelani Ganga) | 10.86 | 🟢 Normal | -0.050 |  |
| 2026-12-08 07:07:59 | Badalgama (Maha Oya) | 4.14 | 🟢 Normal | -0.059 |  |
| 2026-12-08 08:03:06 | Giriulla (Maha Oya) | 2.95 | 🟢 Normal | -0.060 |  |
| 2026-12-08 08:03:52 | Hanwella (Kelani Ganga) | 2.90 | 🟢 Normal | -0.069 |  |
| 2026-12-08 07:03:21 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.152 |  |
| 2026-12-08 08:04:08 | Nakkala (Kumbukkan Oya) | 2.13 | 🟢 Normal | -0.402 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)