# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_07:31:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,549 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 07:31:35 | Panadugama (Nilwala Ganga) | 5.95 | 🟡 Alert | -0.027 |  |
| 2026-11-30 07:25:38 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | -0.008 |  |
| 2026-11-30 07:19:32 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | -0.008 |  |
| 2026-11-30 07:17:56 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-11-30 07:17:33 | Magura (Kalu Ganga) | 2.37 | 🟢 Normal | -0.068 |  |
| 2026-11-30 07:16:41 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.126 |  |
| 2026-11-30 07:14:48 | Urawa (Nilwala Ganga) | 1.24 | 🟢 Normal | -0.027 |  |
| 2026-11-30 07:11:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.10 | 🟢 Normal | -1.103 |  |
| 2026-11-30 07:10:18 | Thanthirimale (Malwathu Oya) | 1.28 | 🟢 Normal | -0.003 |  |
| 2026-11-30 07:07:34 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:07:11 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.009 |  |
| 2026-11-30 07:05:58 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:05:40 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:05:13 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:47 | Badalgama (Maha Oya) | 2.87 | 🟢 Normal | -0.019 |  |
| 2026-11-30 07:04:38 | Siyambalanduwa (Heda Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:30 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:25 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:08 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:04:03 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-11-30 07:03:49 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:03:42 | Thanamalwila (Kirindi Oya) | 1.50 | 🟢 Normal | -0.020 |  |
| 2026-11-30 07:03:25 | Rathnapura (Kalu Ganga) | 2.84 | 🟢 Normal | -0.108 |  |
| 2026-11-30 07:03:23 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-11-30 07:03:13 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:52 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:43 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.030 |  |
| 2026-11-30 07:02:42 | Galgamuwa (Mee Oya) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:38 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:35 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 07:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 07:02:12 | Glencourse (Kelani Ganga) | 10.22 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 07:02:00 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:01:47 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:01:45 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-11-30 07:01:19 | Manampitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.099 |  |
| 2026-11-30 07:01:13 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:00:35 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.030 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 07:25:38 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | -0.008 |  |
| 2026-11-30 07:31:35 | Panadugama (Nilwala Ganga) | 5.95 | 🟡 Alert | -0.027 |  |
| 2026-11-30 07:01:45 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-11-30 07:03:23 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-11-30 07:00:35 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 07:02:12 | Glencourse (Kelani Ganga) | 10.22 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 07:17:56 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-11-30 07:02:35 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 07:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 07:04:30 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:03:13 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:01:13 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:01:47 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:05:58 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:05:13 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:42 | Galgamuwa (Mee Oya) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:25 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:07:34 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:38 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:38 | Siyambalanduwa (Heda Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:52 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:03:49 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:10:18 | Thanthirimale (Malwathu Oya) | 1.28 | 🟢 Normal | -0.003 |  |
| 2026-11-30 07:19:32 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | -0.008 |  |
| 2026-11-30 07:07:11 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.009 |  |
| 2026-11-30 07:04:08 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:02:00 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:05:40 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:04:03 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-11-30 07:04:47 | Badalgama (Maha Oya) | 2.87 | 🟢 Normal | -0.019 |  |
| 2026-11-30 07:03:42 | Thanamalwila (Kirindi Oya) | 1.50 | 🟢 Normal | -0.020 |  |
| 2026-11-30 07:14:48 | Urawa (Nilwala Ganga) | 1.24 | 🟢 Normal | -0.027 |  |
| 2026-11-30 07:02:43 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.030 |  |
| 2026-11-30 07:17:33 | Magura (Kalu Ganga) | 2.37 | 🟢 Normal | -0.068 |  |
| 2026-11-30 07:01:19 | Manampitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.099 |  |
| 2026-11-30 07:03:25 | Rathnapura (Kalu Ganga) | 2.84 | 🟢 Normal | -0.108 |  |
| 2026-11-30 07:16:41 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.126 |  |
| 2026-11-30 06:01:02 | Pitabeddara (Nilwala Ganga) | 2.65 | 🟢 Normal | -0.242 |  |
| 2026-11-30 07:11:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.10 | 🟢 Normal | -1.103 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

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

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)