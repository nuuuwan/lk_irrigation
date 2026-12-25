# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_03:25:16-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,690 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 03:25:16 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.025 |  |
| 2026-12-26 03:15:05 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:14:30 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:12:12 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:12:10 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:11:52 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:11:14 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-26 03:11:02 | Ellagawa (Kalu Ganga) | 5.01 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-26 03:10:46 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.005 |  |
| 2026-12-26 03:10:44 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:10:43 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:10:42 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:10:27 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:09:55 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | -0.059 |  |
| 2026-12-26 03:09:18 | Baddegama (Gin Ganga) | 2.12 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-26 03:08:54 | Manampitiya (Mahaweli Ganga) | 3.85 | 🟡 Alert | 0.027 | 🔺 Rising |
| 2026-12-26 03:08:27 | Urawa (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.113 |  |
| 2026-12-26 03:06:39 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.018 |  |
| 2026-12-26 03:05:46 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 03:05:38 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:05:27 | Hanwella (Kelani Ganga) | 0.83 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-26 03:04:22 | Siyambalanduwa (Heda Oya) | 2.46 | 🟢 Normal | -0.249 |  |
| 2026-12-26 03:04:05 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.060 |  |
| 2026-12-26 03:03:33 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:03:07 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:03:04 | Panadugama (Nilwala Ganga) | 3.85 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-26 03:02:56 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-26 03:02:25 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-26 03:02:20 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:02:17 | Nakkala (Kumbukkan Oya) | 2.06 | 🟢 Normal | -0.091 |  |
| 2026-12-26 03:02:10 | Thalgahagoda (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-26 03:01:58 | Thaldena (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.030 |  |
| 2026-12-26 03:01:42 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:01:42 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:01:38 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:01:27 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 03:01:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:00:27 | Magura (Kalu Ganga) | 2.48 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-26 03:00:20 | Wellawaya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-26 02:56:24 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.153 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 03:08:54 | Manampitiya (Mahaweli Ganga) | 3.85 | 🟡 Alert | 0.027 | 🔺 Rising |
| 2026-12-26 03:00:20 | Wellawaya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-26 03:11:02 | Ellagawa (Kalu Ganga) | 5.01 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-26 03:00:27 | Magura (Kalu Ganga) | 2.48 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-26 03:11:14 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-26 03:02:10 | Thalgahagoda (Nilwala Ganga) | 0.87 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-26 03:09:18 | Baddegama (Gin Ganga) | 2.12 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-26 03:03:04 | Panadugama (Nilwala Ganga) | 3.85 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-26 03:05:27 | Hanwella (Kelani Ganga) | 0.83 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-26 03:01:27 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 03:05:46 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 03:10:46 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.005 |  |
| 2026-12-26 03:14:30 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:10:27 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:02:20 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:03:07 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:01:42 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:10:44 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:15:05 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:01:38 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:01:42 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:12:10 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:05:38 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:12:12 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:11:52 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:01:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-26 03:02:25 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-26 03:02:56 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-26 03:06:39 | Peradeniya (Mahaweli Ganga) | 2.04 | 🟢 Normal | -0.018 |  |
| 2026-12-26 03:25:16 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.025 |  |
| 2026-12-26 03:01:58 | Thaldena (Mahaweli Ganga) | 1.27 | 🟢 Normal | -0.030 |  |
| 2026-12-26 03:09:55 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | -0.059 |  |
| 2026-12-26 03:04:05 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.060 |  |
| 2026-12-26 03:02:17 | Nakkala (Kumbukkan Oya) | 2.06 | 🟢 Normal | -0.091 |  |
| 2026-12-26 03:08:27 | Urawa (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.113 |  |
| 2026-12-26 03:04:22 | Siyambalanduwa (Heda Oya) | 2.46 | 🟢 Normal | -0.249 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)