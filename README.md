# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_17:19:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,243 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 17:19:39 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | -0.080 |  |
| 2026-12-26 17:14:19 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.046 |  |
| 2026-12-26 17:14:03 | Panadugama (Nilwala Ganga) | 4.27 | 🟢 Normal | -0.025 |  |
| 2026-12-26 17:12:06 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.034 |  |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 17:08:27 | Kithulgala (Kelani Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:07:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-26 17:07:38 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:07:25 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.117 |  |
| 2026-12-26 17:06:39 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:06:22 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:05:39 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-26 17:05:05 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:04:31 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:04:25 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-26 17:04:13 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:03:40 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:03:29 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:03:18 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:03:18 | Siyambalanduwa (Heda Oya) | 1.76 | 🟢 Normal | -0.049 |  |
| 2026-12-26 17:03:15 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | -0.030 |  |
| 2026-12-26 17:03:09 | Glencourse (Kelani Ganga) | 8.95 | 🟢 Normal | -0.030 |  |
| 2026-12-26 17:02:52 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-26 17:02:43 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:02:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:02:22 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:02:09 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-26 17:01:50 | Dunamale (Aththanagalu Oya) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:01:23 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:01:19 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:01:19 | Thanamalwila (Kirindi Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:01:15 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.031 |  |
| 2026-12-26 17:01:14 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 17:01:12 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:01:08 | Weraganthota (Mahaweli Ganga) | -0.84 | 🟢 Normal | -0.138 |  |
| 2026-12-26 17:01:07 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 16:58:51 | Manampitiya (Mahaweli Ganga) | 3.65 | 🟡 Alert | -0.053 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 16:58:51 | Manampitiya (Mahaweli Ganga) | 3.65 | 🟡 Alert | -0.053 |  |
| 2026-12-26 17:04:25 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-26 17:07:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-26 17:05:39 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-26 17:02:09 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-26 17:02:52 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-26 17:01:14 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 17:01:07 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-26 17:08:27 | Kithulgala (Kelani Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:03:29 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:04:13 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 16:11:05 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:02:42 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:06:22 | Giriulla (Maha Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:01:12 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:02:43 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:04:31 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:01:23 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:07:38 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:03:40 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:06:39 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:01:19 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 17:03:18 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:05:05 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:02:22 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:01:19 | Thanamalwila (Kirindi Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:01:50 | Dunamale (Aththanagalu Oya) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-26 17:14:03 | Panadugama (Nilwala Ganga) | 4.27 | 🟢 Normal | -0.025 |  |
| 2026-12-26 17:03:09 | Glencourse (Kelani Ganga) | 8.95 | 🟢 Normal | -0.030 |  |
| 2026-12-26 17:03:15 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | -0.030 |  |
| 2026-12-26 17:01:15 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.031 |  |
| 2026-12-26 17:12:06 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | -0.034 |  |
| 2026-12-26 17:14:19 | Thalgahagoda (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.046 |  |
| 2026-12-26 17:03:18 | Siyambalanduwa (Heda Oya) | 1.76 | 🟢 Normal | -0.049 |  |
| 2026-12-26 17:19:39 | Baddegama (Gin Ganga) | 1.92 | 🟢 Normal | -0.080 |  |
| 2026-12-26 17:07:25 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.117 |  |
| 2026-12-26 17:01:08 | Weraganthota (Mahaweli Ganga) | -0.84 | 🟢 Normal | -0.138 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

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

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)